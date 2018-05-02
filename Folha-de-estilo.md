
-----   
[1. Nomeação](#1-nomeação)   
[2. Formatação](#2-formatação)    
[3. Comentários](#3-comentários)               
[4. Estruturas de Decisão](#11-estruturas-de-decisão)        

------------------------------------------------------------------------
### 1. Nomeação
* #### 1.1. Os atributos devem ser nomeados em caixa baixa, com cada palavra separada com um _underscore_ .
          Exemplo : exemplo_de_variavel
* #### 1.2. Os atributos devem ter nomes significativos e auto explicativos.
* #### 1.3. Os métodos e parâmetros devem ser nomeados em caixa baixa, com cada palavra separada com um underscore.
          Exemplo : exemplo_de_metodo()
* #### 1.4. O nome do método deve representar claramente o que ele faz.
* #### 1.5. As classes e interfaces devem ser nomeados com a primeira letra em caixa alta.
* #### 1.6. Os acrônimos devem ser tratados como palavras.

### 2. Formatação
* #### 2.1. O código deve ser identado com espaços, utilizando 4 espaços para cada nível de identação.
* #### 2.2. Os grupos lógicos devem ser separados por uma linha sem nenhum conteúdo.
* #### 2.3. Argumentos com mais de uma linha devem alinhados com o primeiro argumento:
* Correto:
```
  foo = long_function_name(var_one, var_two,
                           var_three, var_four)
```
* Incorreto:
```
  foo = long_function_name(var_one, var_two,
      var_three, var_four)
```



### 3. Comentários
* #### 3.1. Os comentários sempre devem possuir o ponto final, ".", no fechamento do comentário.
* #### 3.2. Os comentários devem estar no mesmo idioma que está sendo utilizada como padrão de desenvolvimento.
* #### 3.3. O início do comentário deve ser feito com uma letra Maiúscula.
* #### 3.4. Deve ser usado # para comentários de uma linha e  para comentários com mais de uma linha o comentário deve estar entre as aspas que indicam o início e o fim do comentário.
* ##### 3.4.1 Exemplo 1 :

```py
def function():
    """
    A test docstring looks like this.
    """                  
 ```

* ##### 3.4.2 Exemplo 2 :

```py
def function():
# Do something.
```

* #### 3.5. Nos testes, o comentário deve indicar o comportamento esperado do teste de forma concisa.

* #### 3.6. Use TODO comentários para código que é temporário, uma solução de curto prazo ou bom o suficiente, mas não perfeito.
* #### 3.7. TODO's deve incluir a sequência TODO em caixa alta, seguido pelo nome da pessoa que melhor pode fornecer contexto sobre o problema referenciado pelo TODO, entre parênteses.Exemplo:

```py
# TODO(Firmino) Mudar esse formato de cálculo.
```
### 4. Estruturas de Decisão
* #### 4.1. Use sempre o "implícito" falso, se possível.
* #### 4.2. Nunca use `==` ou `!=` para comparar _singletons_ como _None_.Use `is` ou `is not`.
* #### 4.3. Nunca compare uma variável booleana com `false` usando `==`. Use `if not x` em vez disso.
* #### 4.4. Para sequências (sequências de caracteres, listas, tuplas), use o fato de que sequências vazias são falsas, então use `if not seq:` ou `if seq:` em vez de `if len(seq):` ou `if not len(seq):`.
* #### 4.5. Ao manipular inteiros, o implícito falso pode envolver mais risco do que benefício (ou seja, manipulação acidental do _None_ como 0). Compare um valor que é conhecido por ser um inteiro (e não é o resultado de `len ()`) contra o inteiro 0.
* #### 4.6. Exemplos:
  * Correto:
```python
     if not users:
         print 'no users'

     if foo == 0:
         self.handle_zero()

     if i % 10 == 0:
         self.handle_multiple_of_ten()
```
  * Incorreto:
```python
     if len(users) == 0:
         print 'no users'

     if foo is not None and not foo:
         self.handle_zero()

     if not i % 10:
         self.handle_multiple_of_ten()
```


### 11. REFERÊNCIAS
 * [1]: [PEP 8 -- Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/)
