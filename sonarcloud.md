### Esse projeto cujo link foi fornecido possui quantas linhas de código?
**R:** 65,729

### Quantos “bugs” conhecidos?
**R:** 0

### Há “code smells”?
**R:** 184

### Quantos testes fazem parte do projeto?
**R:** 2,322

### Há muito código duplicado?
**R:** O projeto possui 1,433 linhas duplicadas correspondendo a 1,4% do código.

### Localize alguma duplicidade e verifique o que poderia ser feito para eliminar essa duplicidade
**R:** Na classe UnclosedResourcesCheck existem dois métodos bastante semelhantes, o checkPreStatement e o checkPostStatement, o método poderia receber um parâmetro que indicasse se é PreStatement ou PostStatement, dessa forma dentro do método para cada tipo seria instanciado um objeto diferente, já que o tanto o syntaxNode.accept() executado dentro desses métodos quanto o retorno deles são os mesmos, assim esses dois métodos (checkPreStatement e o checkPostStatement) seriam reduzidos em apenas 1.

### Qual a classe testada que possui o maior percentual de cobertura mas que é menor que 100%?
**R:** Classe BaseTreeVisitor, com 99.5% do código coberto.
