# Fundamentos y conceptos de POO
**Clase.** Son los modelos sobre los cuáles se construirán los objetos. Una clase, es el razonamiento abstracto de un objeto, mientras que el objeto, es su materialización. 

**Objeto**. Ente abstracto que permite separar los diferentes componentes de un programa. Un objeto es una cosa. Y, si una cosa es un sustantivo, entonces un objeto es un sustantivo.

**Atributo.** Son las características individuales que diferencian un objeto de otro y determinan su apariencia, estado u otras cualidades. Los atributos se guardan en variables denominadas de instancia, y cada objeto particular puede tener valores distintos para estas variables. 

* **Variables de instancia **(campos no estáticos). también denominados miembros dato, son las variables que están definidas dentro de un objeto pero que no tienen un modificador de estáticas (static). Suelen llevar un modificador de visibilidad (public, private, protected) definiéndose.
* **Variable de clase (campos estáticos).** son aquellas variables que están precedidas del modificador static. Esto indica que solo hay una instancia de dicha variable. Es decir, aunque tengamos N objetos de la clase, la variable estática solo se instancia una vez.
* **Variable local.** son variables temporales cuyo ámbito de visibilidad es el método sobre el que están definidas. No pueden ser accedidas desde otra parte del código. Se las distingue de las variables de instancia ya que estas no llevan modificadores de visibilidad delante.

**Modificadores de acceso.** Son palabras claves de los lenguajes de programación orientado a objetos para configurar la accesibilidad a las clases, métodos o propiedades. Suelen llevar un modificador de visibilidad (public, private, protected) definiéndose.

**Instancia.** Es la particularización, realización específica u ocurrencia de una determinada clase. Una instancia es un objeto.

**Método**. Los métodos son los comportamientos o conductas de un objeto y permite identificar la forma en que actúa respecto a su entorno o respecto a otros objetos. Además, representa una operación o función que un objeto realiza. El conjunto de los métodos de un objeto determina el comportamiento general del objeto.

**Métodos de acceso.** Son los métodos o funciones que permiten obtener o modificar los atributos de un objeto. Además, estos métodos tienen la limitación de proveer información acerca del estado de un objeto específicamente sus propiedades.

**Mensaje.** Un mensaje es una comunicación dirigida desde un objeto A ordenando a otro objeto B que ejecute uno de sus métodos con ciertos parámetros asociados al evento que lo generó. Los mensajes son los que permiten la comunicación entre objetos.

**Constructor.** Cuando se crea un objeto es necesario inicializar sus variables con valores coherentes. Esto se hace por medio de un constructor que tiene las siguientes características: Se llama igual que la clase. Retorna una instancia de una clase Pueden existir varios, pero siguiendo las reglas de la sobrecarga de funciones. De entre los que existan, tan sólo uno se ejecutará al crear un objeto de la clase.

**Modificadores de acceso**. Son palabras claves de los lenguajes de programación orientado a objetos para configurar la accesibilidad a las clases, métodos o propiedades.
**Abstracción.** La noción de abstracción permite concentrarse en un problema a un nivel de generalización sin tener en cuenta los detalles irrelevantes de implementación. Existen 2 tipos de abstracción:
* **Procedimental o Funcional:** Secuencia de instrucciones que tienen una funcionalidad específica. 
Permite dotar a la aplicación de operaciones que no están definidas en el lenguaje en el que se está trabajando. Se corresponden con el mecanismo del subprograma (acción que se realiza y argumentos a través de los cuales toma información y devuelve resultados).  Es irrelevante cómo realiza la acción y no importa su tiempo de ejecución.

* **De Datos (Clase).** Colección de datos que definen una instancia o un objeto real. Permiten utilizar nuevos tipos de datos que se definirán especificando sus posibles valores y las operaciones que los manipulan. Cada operación constituye una abstracción funcional. Por ejemplo, Los  datos que representa a una persona.

**Herencia.** Las clases no se encuentran aisladas, sino que se relacionan entre sí, formando una jerarquía de clasificación. Los objetos heredan las propiedades y el comportamiento de todas las clases a las que pertenecen. La herencia organiza y facilita el polimorfismo y el encapsulamiento, permitiendo a los objetos ser definidos y creados como tipos especializados de objetos preexistentes. Estos pueden compartir (y extender) su comportamiento sin tener que volver a implementarlo. Esto suele hacerse habitualmente agrupando los objetos en clases, y estas en árboles o enrejados que reflejan un comportamiento común. Cuando un objeto hereda de más de una clase, se dice que hay herencia múltiple; siendo de alta complejidad técnica por lo cual suele recurrirse a la herencia virtual para evitar la duplicación de datos.

**Sobreescritura.** Consiste en sobreescribir métodos heredados de una Super clase.

**Clase Abstracta.** Este tipo de clases nos permiten crear "métodos generales", que recrean un comportamiento común, pero sin especificar cómo lo hacen. A nivel de código tiene por particularidad que algunos de sus métodos no tienen “cuerpo de declaración“. Una clase que declara la existencia de métodos, pero no la implementación de dichos métodos (o sea, las llaves { } y las sentencias entre ellas), se considera una clase abstracta.
* Una clase es declarada abstracta cuando no es posible crear instancias de ella.
* Una clase debe ser declarada abstracta si posee al menos un método declarada abstracto.
* Un método abstracto es aquel que no posee implementación.

**Polimorfismo.** Comportamientos diferentes, asociados a objetos distintos, pueden compartir el mismo nombre; al llamarlos por ese nombre se utilizará el comportamiento correspondiente al objeto que se esté usando. O, dicho de otro modo, las referencias y las colecciones de objetos pueden contener objetos de diferentes tipos, y la invocación de un comportamiento en una referencia producirá el comportamiento correcto para el tipo real del objeto referenciado. Cuando esto ocurre en "tiempo de ejecución", esta última característica se llama asignación tardía o asignación dinámica. 

* Polimorfismo Ad Hoc. Se refiere a funciones que cambian su comportamiento dependiendo del tipo de argumentos que reciben (sobrecarga de métodos o funciones). La sobrecarga de métodos hace referencia a varios métodos con el mismo nombre, pero con diferentes firmas.
* Polimorfismo paramétrico. El polimorfismo paramétrico permite que las funciones y las clases puedan escribirse de forma genérica, de tal manera que pueda manipular los datos de la misma manera sin importar el tipo
* Polimorfismo de subtipos. Es una forma de polimorfismo en la cual los subtipos de un tipo pueden sustituir el comportamiento de las funciones del supertipo con su propia implementación.

**Interfaz.** Es un conjunto de métodos abstractos y de constantes cuya funcionalidad es la de determinar el funcionamiento de una clase, es decir, funciona como un molde o como una plantilla. También es una descripción de las acciones que un objeto puede hacer. En programación orientada a objetos una interfaz X describe todas las funciones que un objeto debe tener para poder ser un X.

* Una interface es una variante de una clase abstracta con la condición de que todos sus métodos deben ser abstractos. Si la interface va a tener atributos, éstos deben llevar las palabras reservadas static final y con un valor inicial ya que funcionan como constantes por lo que, por convención, su nombre va en mayúsculas.
* Una clase implementa una o más interfaces (separadas con comas ",") con la palabra reservada implements.
* La principal diferencia entre interface y abstract es que una interface proporciona un mecanismo de encapsulación de los protocolos de los métodos sin forzar al usuario a utilizar la herencia.

**Ocultamiento de información**. La información que está dentro de un módulo no es accesible a otros que no la necesiten. Con esto se mantiene la independencia de estos.

**Independencia Funcional.** Se mide mediante cohesión y el acoplamiento entre los módulos. Se busca alta cohesión y bajo acoplamiento.

**Encapsulamiento.** Agrupa estado y comportamiento. Es el proceso de almacenar en una misma sección los elementos de una abstracción que constituyen su estructura y su comportamiento. También se define como el ocultamiento del estado, es decir, de los datos miembro de un objeto de manera que solo se pueda cambiar mediante las operaciones definidas para ese objeto.

**Cohesión (Coherente).** Un módulo es altamente cohesivo cuando lleva a cabo solo una tarea dentro del procedimiento y requiere poca interacción con el resto de los procedimientos. De lo contrario, es poco cohesivo cuando realiza tareas muy diferentes o sin relación entre ellas.

* **Tipo de Cohesión:**
*** Funcional.** Cuando las sentencias de un mismo módulo están relacionadas en el desarrollo de una única función (alta cohesión).
*** Coincidental (Casual).** Cuando las tareas llevadas a cabo no están relacionadas o tienen poca relación (baja cohesión).
*** Lógica.** Cuando las sentencias se relacionan lógicamente.
*** Temporal**. Cuando las sentencias deben ejecutarse en el mismo intervalo de tiempo.
*** Procedimental.** Cuando las sentencias tienen que ejecutarse en un orden específico.
*** Comuniacional.** Cuando los elementos de procesamiento se centran en los datos de entrada y salida.
	
**Acoplamiento. **Es la medida de interconexión entre los módulos. Existen diferentes niveles de acoplamiento:
*** Bajo.** Acoplamiento de datos o de marca.
*** Moderado.** Acoplamiento de control.
*** Alto.** Acoplamiento común. externo o de contenido.

**Desacoplamiento.** Medida de (baja) dependencia entre dos partes/módulos.

**Refinamiento.** El refinamiento es un proceso de elaboración. Con la abstracción son conceptos complementarios. La abstracción permite especificar procedimientos y datos sin considerar detalles de grado menor. El refinamiento ayuda a revelar los detalles de grado menor mientras se realiza el diseño.

**Refactoring.** Es una técnica de reorganización que simplifica el diseño de un componente sin cambiar su función o comportamiento. Cuando se refactoriza se busca redundancias, elementos innecesarios, algoritmos o estructuras de datos que no aplican.

**Arquitectura.** Es la estructura general del software y las formas en que proporciona una integridad conceptual para un sistema.

**Patrones.** Describe una estructura de diseño que resuelve un problema de diseño particular dentro de un contexto específico.

**Modularidad.** El software se divide en componentes nombrados y abordados por separado, llamados frecuentemente módulos, que se integran para satisfacer los requisitos del problema.
Permiten utilizar nuevos tipos de datos que se definirán especificando sus posibles valores y las operaciones que los manipulan. Cada operación constituye una abstracción funcional.

**Diagrama de clases**. Cuando se está planteando el diseño y el modelo de los objetos mediante la abstracción, existe una forma de plasmar esos prototipos a través de un diagrama de clases. Formalmente, se describe como un tipo de diagrama de estructura estática que representa la estructura de un sistema mostrando las clases, sus atributos, operaciones (o métodos), y las relaciones entre los objetos.

