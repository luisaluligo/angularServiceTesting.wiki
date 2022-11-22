![image](https://user-images.githubusercontent.com/70477051/203217966-7f18fd2d-bfc4-4be0-b960-c8a375137fd6.png)

Algunas de las funciones que nos facilitan los test son las siguientes:

* **describe('', ()) ** => Es la función que engloba un conjunto de pruebas
* ** beforeEach(())** => Ejecuta una función antes de cada conjunto de pruebas.
* **it('', ())** => Define cada una de las pruebas a realizar
* **expect(valor) **=> La función expect es el núcleo del mecanismo de verificación de una prueba.

expect(true)
Permite describir una aserción pasándole como parámetro un valor que se ha de probar. 
* **Los Matchers** => son expresiones que dan lógica a la afirmación:

    toBe() El método toBe es un matcher que permite especificar que el valor pasado a expect debe ser igual al valor pasado como parámetro. 

    toContain() que lo actual posea lo esperado.

Cuando hacemos testing, los archivos de test que se nos generan o que generamos se llaman specs, así que estos van a ser los archivos en los que los vamos a escribir.

Demos un repaso de lo que vimos en nuestro proyecto de testing service angular:

1. [Matchers](#Topic-subtitle-1)
2. [Reporte de cobertura](#Topic-subtitle-2)
3. [Mocha Report](#Topic-subtitle-3)
4. [Unit tests: servicios](#Topic-subtitle-4)
5. [Reporte de cobertura](#Topic-subtitle-5)
6. [Servicios con dependencias](#Topic-subtitle-6)
7. [Spies](#Topic-subtitle-7)
8. [Mocking](#Topic-subtitle-8)
9. [Jasmine Spy](#Topic-subtitle-9)

# **Matchers**
Son funciones de comparación para comparar realmente el resultado esperado y el real  de los valores de prueba.
Los matchers son la función de JavaScript que realiza una comparación booleana entre una salida real y una salida esperada. 
Hay dos tipos de matchers : Inbuilt matcher y Custom matchers.

# **Reporte de cobertura**
Es la métrica que te indica cuanto código de tu aplicación está siendo afectado, es decir, han sido ejecutadas por las pruebas unitarias, y qué partes no lo han sido.

Un Reporte de cobertura de código tiene muchísimas ventajas, ya que nos permite saber en todo momento si nuestras pruebas unitarias están cubriendo la mayor parte de nuestro código o no.

# **Mocha Report**
es un Reporter facilita la lectura  y entendimiento de las pruebas 

# **Unit tests: servicios**
Los servicios suelen ser los archivos en los que es mas fácil realizar pruebas unitarias, comparandolos con los componentes.

# **Servicios con dependencias**

Los servicios a menudo dependen de otros servicios que Angular inyecta en el constructor. En muchos casos, es fácil crear e inyectar estas dependencias a mano mientras se llama al constructor del servicio.

El MasterService es un ejemplo simple

# **Spies**
Un Spies proporciona un conjunto de métodos y propiedades que permiten trazar una cantidad importante de información relativa a su ciclo de vida. Va a ser posible detectar el número de llamadas a este mediante la propiedad calls, recuperar los parámetros pasados mediante la propiedad args, así como recuperar la información correspondiente a su última ejecución mediante el método mostRecent

# **Mocking**

En el caso del servicio $http, es necesario reemplazar las llamadas al servidor por respuestas prestablecidas. Es posible, entonces, forzar al servicio a generar respuestas o errores específicos para poder cubrir el conjunto de casos. Las pruebas unitarias necesitan una ejecución rápida (para que se resuelvan rápidamente durante la fase de desarrollo), y el hecho de prestablecer las respuestas sin tener que contactar con un servidor mejora, también, el tiempo de ejecución de las pruebas que explotan este servicio.

Para facilitar la tarea de mocking del servicio $http, AngularJS proporciona un mock del servicio $httpBackend dentro del módulo ngMocks

# **Jasmine Spy**

Jasmine proporciona un tipo de objeto capaz de trazar todas las acciones realizadas sobre él. Este tipo de objeto resulta útil, por ejemplo, en el caso de que sea necesario verificar que un método se ha invocado correctamente al menos una vez, o que cierto parámetro se ha pasado durante una llamada.

Un Spy se crea mediante una llamada al método createSpy sobre el objeto Jasmine, pasándole como parámetro el nombre del Spy


