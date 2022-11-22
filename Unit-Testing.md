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
1. 