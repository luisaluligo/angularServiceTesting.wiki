![image](https://user-images.githubusercontent.com/70477051/203217966-7f18fd2d-bfc4-4be0-b960-c8a375137fd6.png)

Algunas de las funciones que nos facilitan los test son las siguientes:

* **describe('', ()) ** => Es la función que engloba un conjunto de pruebas
* ** beforeEach(())** => Ejecuta una función antes de cada conjunto de pruebas.
* **it('', ())** => Define cada una de las pruebas a realizar
* **expect(valor) **=> Verifica el resultado
* **Los Matchers** => son expresiones que dan lógica a la afirmación:

    toBe() significa que lo actual sea lo esperado. 

    toContain() que lo actual posea lo esperado.

Cuando hacemos testing, los archivos de test que se nos generan o que generamos se llaman specs, así que estos van a ser los archivos en los que los vamos a escribir.

Demos un repaso de lo que hicimos en nuestro repo:

1. [Matchers](#Topic-subtitle-1)
2. [Reporte de cobertura](#Topic-subtitle-2)
3. [Mocha Report](#Topic-subtitle-3)
4. [Unit tests: servicios](#Topic-subtitle-4)
5. [Reporte de cobertura](#Topic-subtitle-5)
6. [Servicios con dependencias](#Topic-subtitle-6)
7. [Spies](#Topic-subtitle-7)
8. [Mocking](#Topic-subtitle-8)
9. [Jasmine Spy](#Topic-subtitle-9)