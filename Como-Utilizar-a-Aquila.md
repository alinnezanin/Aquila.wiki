A Aquila é uma ferramenta para auxiliar o trabalho de automação de testes funcionais. Esta ferramenta aplica a técnica de testes baseados em modelos para geração dos Scripts de teste. Esta técnica garante que todos os caminhos de teste serão cobertos pela ferramenta.

Além disso Aquila faz uso de cenários para geração dos Script de teste, então, primeiramente você precisará criar estes cenários. Estes cenários deverão ser criados em um arquivo com extensão .feature e podem ser criados no editor de texto de sua preferência. Estes cenários seguem a estrutura GHERKIN e adicionam a esta estrutura informações de teste e sistema. Estas informações adicionais podem ser vistas a seguir, bem como, no diretório raiz deste repositório você pode localizar o arquivo exemplo.feature que é um arquivo te feature completo criado para ser utilizado na Aquila e que permite efetuar testes da seguinte aplicação http://toolsqa.com/automation-practice-form/


1. <URL> indica o local do sistema onde deve ser iniciado o teste
2. {cenario} utilizado caso um cenário esteja vinculado a outro
3. click representa o clique em algum campo do sistema
4. put representa inserção de valor em campo
5. use-valid-data significa preenchimento de todos os campos com valores válidos
6. dont-fill-out indica que um campo não será preenchido
7. checked indica seleção em checkbox 
8. choose indica seleção em radiobutton
9. select-data indica seleção em campo de lista
10. mouse-over indica movimentação do mouse sobre um campo
11. enable indica que um campo deverá estar ativo
12. disable  indica que um campo deverá estar inativo
13. showed indica que algo será exibido em algum local aleatório da tela
14. opened
15. showed-title indica a abertura de nova tela
16. showed-valor indica a verificação de que um valor esta sendo exibido em um campo específico.


Ao criar cenários aquila caso você insira uma palavra com a grafia errada ou um comando desconhecido pela Áquila, é gerado um arquivo que foi chamado de biblioteca. Esta biblioteca é um método que complementa o script principal de testes e diz respeito a esta parte não compreendida da especificação. Esta medida é tomada para que você possa corrigir o erro sem que seja necessário regerar todo o script e também garantindo que se em algum momento regerar o script esta parte de código estará separada não sendo perdida.

