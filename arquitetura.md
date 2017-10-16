# JArchitect

## Funcionalidades
Essa ferramenta faz uma análise no código na qual verifica vários parâmetros de uma vez só, dentre eles:
* **Métricas da Aplicação:** Fornece informações sobre a topologia da aplicação
* **Métricas de Projeto:** Fornece informações sobre o tamanho de cada projeto dentro da aplicação em relação a linhas de códigos dentro outros parâmetros.
* **Visão Visualjarchitect:** Mostra o tamanho dos projetos, pacotes, tipos e métodos em termos de linha de código.
* **Verificação de Abstralidade:** Mostra os princípios de abstração aplicados na aplicação.
* **Dependências do Projeto:** Mostra em uma tabela ou em um diagrama toda as dependências da aplicação analisada.
* **Ordem de construção do Projeto:** Fornece uma das possíveis ordens de construção da aplicação, mostrando possíveis ciclos de dependências.
* **Métricas de Tipo:** Fornece uma tabela com essas informações.
* **Consultas e restrições CQLinq:** Mostra as restrições CQLinq que foram violadas na aplicação.

## Resultados da execução do JArchitect:
Para executar o projeto foi escolhido o projeto [Frogger](https://github.com/vitalius/Frogger), um jogo feito em java. Foi analisado o arquivo **.jar** do mesmo. Os resultados da análise estão abaixo:

#### Alertas de Qualidade de Código:
![captura de tela 2017-10-16 as 10 37 41](https://user-images.githubusercontent.com/19656573/31612414-68fe5c6a-b25e-11e7-937f-a940df152231.png)
![captura de tela 2017-10-16 as 10 37 49](https://user-images.githubusercontent.com/19656573/31612415-6a288250-b25e-11e7-8aa8-3acb66b04d82.png)
![captura de tela 2017-10-16 as 10 37 56](https://user-images.githubusercontent.com/19656573/31612418-6c26b34c-b25e-11e7-9224-26044c7ae351.png)
![captura de tela 2017-10-16 as 10 38 02](https://user-images.githubusercontent.com/19656573/31612420-6e32f4b6-b25e-11e7-93de-5929c5bf47b7.png)

#### Alertas de Design de POO (Orientação a objetos)
![captura de tela 2017-10-16 as 10 38 16](https://user-images.githubusercontent.com/19656573/31612424-70209134-b25e-11e7-99ec-0ceb16c0edab.png)

#### Alerta de Design
![captura de tela 2017-10-16 as 10 38 24](https://user-images.githubusercontent.com/19656573/31612426-71fee4c4-b25e-11e7-9c62-80624066a5a8.png)

#### Alertas de Melhores práticas de programação (note que estes são os problemas mais críticos pela marca vermelha sob o alerta)
![captura de tela 2017-10-16 as 10 38 32](https://user-images.githubusercontent.com/19656573/31612428-742f29f2-b25e-11e7-879c-a3f77a650ede.png)
![captura de tela 2017-10-16 as 10 38 39](https://user-images.githubusercontent.com/19656573/31612433-772ca508-b25e-11e7-8a78-6b1f7e5a5ec8.png)

#### Alertas de Visibilidade
![captura de tela 2017-10-16 as 10 38 51](https://user-images.githubusercontent.com/19656573/31612434-7939cb64-b25e-11e7-9053-6c28ca84ac99.png)
![captura de tela 2017-10-16 as 10 38 55](https://user-images.githubusercontent.com/19656573/31612448-80495f14-b25e-11e7-970a-6fd625f6d7f3.png)
![captura de tela 2017-10-16 as 10 39 00](https://user-images.githubusercontent.com/19656573/31612476-99572da6-b25e-11e7-948c-787187ff71a4.png)
![captura de tela 2017-10-16 as 10 39 04](https://user-images.githubusercontent.com/19656573/31612480-9bf31a5c-b25e-11e7-8d0c-00d10a3f68b2.png)

#### Alertas de Pureza - Imutabilidade - Efeitos Colaterais
![captura de tela 2017-10-16 as 10 39 13](https://user-images.githubusercontent.com/19656573/31612484-9fd5ff4a-b25e-11e7-9184-7f88341343a1.png)
![captura de tela 2017-10-16 as 10 39 20](https://user-images.githubusercontent.com/19656573/31612487-a21d58de-b25e-11e7-8179-9fa113947786.png)

#### Alerta de Padronização de Nomes
![captura de tela 2017-10-16 as 10 39 25](https://user-images.githubusercontent.com/19656573/31612493-a5b5240e-b25e-11e7-9041-5e1692b115b1.png)

#### Métricas da aplicação
![captura de tela 2017-10-16 as 10 39 45](https://user-images.githubusercontent.com/19656573/31612495-a87c8420-b25e-11e7-88b1-8e04b7122206.png)

#### Estatísticas da aplicação
![captura de tela 2017-10-16 as 10 39 51](https://user-images.githubusercontent.com/19656573/31612499-ab236068-b25e-11e7-9127-d7cf8a2f4243.png)