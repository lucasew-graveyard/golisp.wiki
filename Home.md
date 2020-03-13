
![comic](https://imgs.xkcd.com/comics/lisp_cycles.png)

Golisp (Go + LISP) é uma linguagem interpretada incorporável em programas Go. É uma linguagem baseada nas ideias do LISP (LISt Processor). O objetivo principal desta é de scripting em programas em Go. Testes estão sendo feitos para uma integração com persistência de bancos de dados. Qualquer feedback construtivo é muito bem vindo. A linguagem, por mais que funcione, ainda está em maturidade experimental. Coisas podem quebrar e mudar a qualquer momento.

Para lidar com os componentes nativos da linguagem esta utiliza muito type casting e reflection. Ao criar uma função golisp em go esta tem que seguir uma assinatura predefinida ou o valor será interpretado errado.

As coisas chamáveis em golisp estão divididas em dois setores: macros e funções

Macros são como funções, a única diferença é que os seus parâmetros são repassados sem passar por um processo de eval.
Funções podem ser de dois tipos: nativas ou não-nativas. A diferença é que as não nativas são escritas em golisp e as nativas em Go.

No mundo Lisp existe o conceito de que existe uma AST e esta pode ser interpretada como código ou como dados. Ao chamar uma macro você está passando os parâmetros como dados, ao chamar uma função você está passando como código que será primeiramente processado.

Macros possuem a seguinte assinatura de função:

```golang
func (vm vm.LispVM, v ...data.LispValue)
```

Enquanto funções possuem a seguinte assinatura:

```golang
func (vm vm.LispVM, v ...data.LispValue)
```

A relação de todos os critérios para um objeto ser considerado um valor estão [aqui](../tree/master/data/definitions.go)
