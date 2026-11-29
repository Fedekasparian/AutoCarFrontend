# Arquitectura y modelo de objetos · Entrega final

## Desde el navegador hasta los datos

```mermaid
flowchart TD
    Web["Navegador · HTML, CSS y JavaScript"] --> Proxy["Vercel · middleware para /api"]
    Proxy --> API["Render · Apache y API PHP"]
    API --> Datos["Neon · PostgreSQL"]
    API --> Documentos["Firestore · avisos y búsquedas"]
    Acciones["Recolección e importación · GitHub Actions"] --> Documentos
    API --> MP["Mercado Pago · Orders"]
    MP -->|Aviso de estado| API
```

El navegador consume la API en el mismo origen. En PHP, el router aplica los permisos antes de pasar al controlador. Por ejemplo, al firmar un informe, el controlador comprueba quién es el mecánico y el estado del pedido, valida el checklist y guarda la firma y los pedidos de presupuesto en una transacción. Al volver del checkout, el servidor consulta el estado de la orden al proveedor. Las publicaciones propias, los eventos de uso y los cobros se guardan en PostgreSQL. La importación de avisos externos y las consultas del metabuscador usan la base de documentos.

## Modelo del dominio

```mermaid
classDiagram
    Rol "1" -- "0..*" Usuario : asignado a
    Usuario "1" -- "0..1" Taller : registra
    Usuario "1" -- "0..1" Empresa : representa
    Usuario "1" -- "0..*" Vehiculo : publica
    Usuario "1" -- "0..*" Inspeccion : pide como comprador
    Taller "1" -- "0..*" Inspeccion : recibe como inspector
    Vehiculo "0..1" -- "0..*" Inspeccion : aviso propio
    Inspeccion "1" *-- "0..*" Item : contiene
    Inspeccion "1" -- "0..1" Cobro : pago en checkout
    Item "1" -- "0..*" Presupuesto : arreglo cotizado
    Taller "1" -- "0..*" Presupuesto : recibe para cotizar
    Modelo "1" -- "0..*" FallaTipica : tiene
    Usuario "0..1" -- "0..*" FallaTipica : propone
    FallaTipica "1" *-- "0..*" FallaVoto : confirman o descartan
    Usuario "1" -- "0..*" FallaVoto : vota como mecánico
    Usuario "0..1" -- "0..*" ParametroCambio : cambia
    Parametro "1" *-- "0..*" ParametroCambio : historial
    class Inspeccion {
        url
        fuente
        estado
        precio
        conclusion
        firmada_at
        huella
    }
    class Item {
        codigo
        resultado
        nota
    }
    class Presupuesto {
        estado
        monto
        vigente_hasta
    }
    class Cobro {
        orden_id
        monto
        estado
    }
    class FallaTipica {
        marca
        modelo
        item_codigo
        titulo
        origen
        fuente_url
        creada_por
    }
    class FallaVoto {
        confirma
        created_at
    }
    class Parametro {
        clave
        valor
        minimo
        maximo
        unidad
    }
    class ParametroCambio {
        valor_anterior
        valor_nuevo
        created_at
    }
```

**Cómo leer el modelo.** El comprador y el mecánico son usuarios distintos. En PostgreSQL el taller se identifica por su `usuario_id`. Un pedido para un aviso externo conserva la URL y la fuente, y puede carecer de `vehiculo_id`. Cada cotización identifica inspección, ítem y taller. El taller que revisó el auto queda excluido de esa ronda.

**Fallas típicas.** Cada falla es de una marca y un modelo del catálogo y de un ítem del checklist. `origen` dice si la cargó el admin desde internet (con `fuente_url` obligatoria) o la propuso un mecánico (`creada_por`). Los mecánicos la confirman o la descartan con un voto cada uno (`FallaVoto`, clave mecánico + falla), y con los votos que pide el parámetro `fallas_votos_confirmar` queda confirmada o descartada.

**Parámetros.** Los números del negocio (comisión, precio mínimo, sugerido y máximo, pesos de "para vos", votos para confirmar una falla) no están fijos en el código: son filas de `Parametro` con su mínimo y máximo, que el admin cambia desde el panel. Cada cambio queda anotado en `ParametroCambio` con el valor anterior, el nuevo, quién y cuándo.

**Ejemplo de objetos.** Una compradora elige un taller para revisar un Fiesta encontrado en el metabuscador. Su inspección apunta al aviso externo. El ítem «frenos» guarda lo que el taller observó en ese Fiesta. Otro taller recibe el pedido de presupuesto para ese mismo ítem. Cuando responde con una oferta vigente, el comprador la ve en el informe. El dato de que otros Fiesta tuvieron problemas de frenos se calcula por modelo y se muestra por separado.

## Del modelo al código

En la API, el controlador coordina clases con responsabilidades distintas. La huella se calcula a partir del contenido que se va a firmar; luego se persiste el informe y se solicitan las cotizaciones.

```mermaid
classDiagram
    MecanicoController ..> Checklist : valida
    MecanicoController ..> Huella : calcula
    MecanicoController ..> Inspeccion : guarda
    MecanicoController ..> Presupuestos : solicita
    Presupuestos ..> CostoTotal : selecciona talleres
    class MecanicoController {
        +firmar(id)
    }
    class Checklist {
        +validarItems(items, completo)
        +faltanFotos(items, conFoto)
    }
    class Huella {
        +calcular()
    }
    class Inspeccion {
        +guardarInforme()
        +firmar()
    }
    class Presupuestos {
        +pedir()
        +responder()
    }
    class CostoTotal {
        +elegirTalleres()
        +calcular()
    }
```

| Responsabilidad | Componentes del backend | Datos |
|---|---|---|
| Pedir y firmar | `Inspecciones/Pedido`, `MecanicoController`, `Checklist` y `Huella` | Pedido, ítems, fotos y firma |
| Cotizar y orientar | `Presupuestos`, `CostoTotal` y `FallasTipicas` | Ofertas por ítem y observaciones por marca y modelo |
| Mostrar la verificación | `Catalogo/Verificacion` | Última inspección firmada en los últimos 90 días, conclusión y coincidencia con los datos actuales del aviso |
| Cobrar la inspección | `Pagos/Cobros` y `MercadoPago` | Orden y estado del proveedor vinculados a la inspección |
| Interpretar el uso | `Estadisticas`, `Afiliacion` y `Empresas` | Eventos, preferencias, inspecciones, clics y liquidaciones |
