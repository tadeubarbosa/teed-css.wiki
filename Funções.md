[extends](#extends), [sum](#sum), [subtract](#subtract), [divide](#divide), [multiply](#multiply), [dump](#dump)

As funções são encontradas dentro dos arquivos `.teedcss`.

#### Extends
> extends (class|id|element)

> Copia os atributos do elemento requisitado.


>  ex.:

>  .class

>      background red

> .element

>     extends .class

>     color blue

> .element { background:red; color:blue; }

#### Sum
> sum(_**([a-zA-Z0-9]{1,}) ([a-zA-Z0-9]{1,})**_)

> Soma dois ou mais números, retornando `px`, `cm` etc caso necessário.

> ex.: width sum(900 47px)  ----->  width 947px

#### Subtract
> subtract(_--([a-zA-Z0-9]{1,}) ([a-zA-Z0-9]{1,})**_)

> Subtrai dois ou mais números, retornando `px`, `cm` etc caso necessário.

> ex.: width subtract(970px 10) ---->  width 960px

#### Divide
> divide(_**([a-zA-Z0-9]{1,}) ([a-zA-Z0-9]{1,})**_)

> Divide dois ou mais números, retornando `px`, `cm` etc caso necessário.

> ex.: width divide(900px 3) ---->  width 300px

#### Multiply
> multiply(_**([a-zA-Z0-9]{1,}) ([a-zA-Z0-9]{1,})**_)

> Multiplica dois ou mais números, retornando `px`, `cm` etc caso necessário.

> ex.: width multiply(3 100px) ---->  width 300px

#### Dump
> dump(_**([a-zA-Z0-9]{1,})**_)

> Debuga variáveis a partir do `css`.

> ex.: width dump($Width) ---->  'print variable content'