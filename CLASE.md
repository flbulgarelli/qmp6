# Interfaces entrantes vs salientes

¿Saliente o entrante? Ejes a analizar:
    - la información (¿nos llega o la mandamos?)
          - QMP <= AccuWeather
    - el control: ¿llamamos al sistema externo o el sistema externo nos llama?
          - QMP => (pedido de información) AccuWeather
          - A esto es a lo que le damos importancia para hablar de si es entrante o **saliente**

Lema: Si cuando necesitamos información la pedimos y nos la dan => estamos ante una estructura bien clásica de control directo.


¿Protocolo de comunicación con el API de AccuWeather?

  - Protocolos de Red: HTTP/REST, gRPC,etc (GET /weather?city=buenos%20aires)
  - Clásico envío de mensajes (a componentes de una biblioteca externa que tiene por fin service como medio de comunicación con el sistema externo, en otras palabras, una SDK)

```ts
enum Ciudad {
  BuenosAires,
  LaPaz,
  Quito,
  Cochabamba
}

// ¿que **** es un servicio?
// => regla práctica: NUNCA llamen a algo servicio
// => regla práctica: casi cualquier cosa que contenga
//    la palabra Servicio en su nombre de clase/interfaz en esta materia está MAL. OJO.
interface ServicioMeteorologico {
  dameTemperatura(ciudad: Ciudad): number
}

// ahora sí, vamos a la implementación
// opcion 1 => INCORRECTA
//          No es que no conviene, o no es lo mejor, simplemente no se puede.
class AccuWeatherApi implements ServicioMeteorologico {
  AccuWeatherApi() {...}
}

// opcion 2: es posible, y encaja además con la estructura clásica de un patrón adapter
class ServicioMeteorologicoAccuWeather implements ServicioMeteorologico  {
  ServicioMeteorologicoAccuWeather(api: AccuWeatherApi) { ... }

  dameTemperatura(ciudad: Ciudad): number {
    List<Map<String, Object>> resultado = this.api.getWeather(ciudad.toString())
    return Number.valueOf(resultado.get(0).get("temperature"))
  }
}

class ServicioMeteorologicoSMN implements ServicioMeteorologico  {
  ServicioMeteorologicoSMN(url: string) { ... }

  dameTemperatura(ciudad: Ciudad): number {
    // con retrofit es un poco másfacil, pero no mucho más facil
    // este ejemplo se parece un poco más a jersey

    var clienteHttp = new ....()

    List<Map<String, Object>> resultado = api.getWeather(ciudad.toString())
    var parametros = new HashMap<>()
    parametros.set("ciudad", ciudad.toString())

    var resultado = clienteHttp.get("/temperatura", parameteros)
    ...
    return temperaturaExtraidaDelResultado
  }
}



```

> Parentésis importante: casi siempre un objeto "sistema" está mal (es decir, uno con el nombre del sistema, o incluso con el nombre "sistema")

Preguntas (en términos de tipos, no de objetos):

1. ¿quién "usa" a AccuWeatherApi? => ServicioMeteorologicoAccuWeather
2. ¿quién "usa" a ServicioMeteorologicoAccuWeather? => "Nadie" (del conjunto de objetos que resuelven problemas estructurales ni de comportamiento) => lo conoce solo un componente creacional
3. ¿quién "usa" a ServicioMeteorologico? => Guardarropa / GeneradorDeSugerencias
                                            / GeneradorDeAtuendo / AsesorDeModa (depende de su diseño)


```plantuml
Guardarropas -> ServicioMeteorologico

ServicioMeteorologico <|- ServicioMeteorologicoAccuWeather
ServicioMeteorologico <|- ServicioMeteorologicoSMN

ServicioMeteorologicoAccuWeather -> AccuWeatherApi
```

```ts
class Guardarropas {

  // noten que no estoy pasando al clima por parámetro,
  // estoy asumiendo que la obtención del clima ya se resuelve acá dentro
  generarSugerencias(): List<Sugerencias>

  // asumamos además que ya tenemos esto funcionando así,
  // luego podemos discutir un poco más sobre por qué esto nos conviene
  actualizarSugerencias(): void {
    var nuevasSugerencias = this.generarSugerencias()
    this.sugerencias = nuevasSugerencias
  }

  dameSugerenciasActuales() {
    return this.sugerencias
  }

  // detallecito: esto es solo para la parte de "una sugerencia"
  dameUnaSugerencia() {
    return this.dameSugerenciasActuales().getFirst()
  }
}
```

> Requerimiento: Como usuarie de QueMePongo quiero tener una sugerencia diaria de qué ponerme y que  todas las mañanas, diariamente, esta sea actualizada
>
> lo interesante acá es que se ejecuta _periodicamente_


Idea rustica:

1. Tener un punto de entrada:
    * clase main con un método `main`
2. Tener una forma de obtener a todos los elementos (guardarropas) que quiero activar `actualizarSugerencias()`
    * usar un repositorio
    * usar un foreach
3. Ejecutar ese punto de entrada de forma manual
    * compilarlo
    * empaquetarlo => tomar todos los resultados de compilación, sumarle los compilados de las dependencias externas, combinarlos entre sí en un sólo paquete de extensión .jar y agregarle cierta metadata: `mvn package` (usando el `assembly` plugin)
    * ese paquete se podrá ejecutar luego usando `java -jar elpaquete.jar`

```java
public class MainDeActualizarSugerencias {
  public static void main(String[] args) {
    // dos opciones mas o menos similares
    List<Guardarropa> guardarropas = RepoGuardarropas.INSTANCE.dameTodos()
    // List<Guardarropa> guardarropas = RepoUsuaries.INSTANCE.dameTodos().map(usuarie => usuarie.getGuardarropas())

    for (Guardarropa guardarropa : guardarropas) {
      guardarropa.actualizarSugerencias()
    }
  }
}
```

Pero si agregamos a esta idea rústica crontab => tenemos una tarea programada. A esta estrategia se la conoce como "planificación externa". Hay otra que es la planificación interna => NO LA USAMOS.

  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL
  NO USEN PLANIFICACION INTERNA NI EL TP NI EN PARCIAL

> Como empleade de QueMePongo quiero poder disparar el cálculo de sugerencias diarias para todos los usuarios para poder ejecutar esta acción a principio de cada día.

Es más de lo mismo: apunta a configurar el cron para que ejecuta a las `0 0 * * *`


> Como usuarie de QueMePongo, quiero poder conocer cuáles son las últimas alertas meteorológicas publicadas en el sistema para estar informado (pudiendo verlas, por ejemplo, al entrar en quemepongo.com)

```ts
class RepoAlertas {
  dameTodas(): List<Alerta>

  addAlerta(alerta: Alerta)
  reemplazarAlerta(alertas: List<Alerta>)
}
```

> Como empleade de QueMePongo, necesito poder disparar un proceso que consulte y actualice la lista de alertas publicadas en el sistema para tener control sobre cuándo se publican las mismas

```ts
class RepoAlertas {
  dameTodas(): List<Alerta>

  addAlerta(alerta: Alerta)
  reemplazarAlertas(alertas: List<Alerta>)

  actualizarAlertas(): void {
    ServicioMeteorologico servicioMeteorologico = ...
    var alertas = servicioMeteorologico.dameAlertas()
    this.reemplazarAlertas(alertas)
  }
}
```

> Lema: los mensajes que son void y que no toman argumentos son muy fáciles de llamar y por eso son los privilegiados
> a la hora implementar tareas programadas


```ts
class MainDeActualizacionDeAlertas {
  // una vez compilado y empaquetado, lo llamamos desde un crontab cada 30 minutos:  30 * * * *
  main(...) {
    RepoAlertas.actualizarAlertas()
  }
}
```


> Como usuarie de QuéMePongo quiero que se actualice mi sugerencia con las condiciones climáticas actualizadas cuando se genere algún alerta durante el día
> Como usuarie de QueMePongo quiero tener la posibilidad de que ante una alerta de tormenta la app me notifique que debo llevarme también un paraguas
> Como usuarie de QueMePongo quiero que ante una alerta meteorológica de granizo la app  me notifique que evite salir en auto
> Como usuarie de QueMePongo quiero poder recibir un mail avisándome si se generó algún alerta meteorológico y cuál
> Como usuarie de QuéMePongo [quiero poder configurar cuáles de estas acciones (notificaciones, mail, recálculo) quiero que se ejecuten y cuáles no], además de soportar nuevas acciones a futuro. (No nos interesará, sin embargo, soportar nuevas alertas)

Pausa de análisis:
  - qué eventos hay ahora? => hay alerta <=== / lluvia, granizo, viento
  - que acciones se desencadenan? => enviar mail, actualizar sugerencia, sugerir llevar un paraguas,



```ts
class RepoAlertas {
  observadores: List<ObservadorDeAlertas>

  reemplazarAlertas(alertas: List<Alerta>) {
    this.alertas = alertas

    for (alerta : alertas) { // este doble for es algo de QMP

      // el for interesante del observer es éste
      for(observador : this.observadoresDeAlertas) {
        observador.notificarAlerta(alerta)
      }
    }
  }
}

interface ObservadorDeAlertas {
  notificarAlerta(alerta: Alerta): void
}

class ObservadorDeAlertasQueEnviaMail implements ObservadorDeAlertas {
  notificarAlerta(..) {
    enviarUnMail(... a que mail...)
  }
}

class ObservadorDeAlertasQueActualizaSugerencias implements ObservadorDeAlertas {
  notificarAlerta(..) {
    actualizarSugerencias()
  }
}

class ObservadorDeAlertasQueSugiereLlevarParaguas implements ObservadorDeAlertas {
  notificarAlerta(..) {
    mandarleQueSugieraParaguas()
  }
}
```