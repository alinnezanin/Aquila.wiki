Aquila é uma DSL projetada como um extensão da DSL Gherkin. Por este motivo, as TAGs Givem, Whem, Them e And estão presentes nos cenários escritos com a linguagem Aquila. Somada a elas são adicionas novas TAGs, que representam o comportamento que o sistema deverá ter e o resultado esperado para cada ação.

* A Tag GIVEN é utilizada para marcar o inicio do teste, podendo referenciar uma URL através da TAG <URL> ou então marcar que parte de um outro cenário através da tag {cenário}.

* A TAG WHEN juntamente com a TAG AND, representa ações que podem ser feitas no sistema. Juntamente com estas TAGs são utilizadas TAGs Aquila, específicas para representar ações que são feitas no sistema, sendo elas as seguintes:

click[nome do botão]: Representa um click (botão, link, campo …)    
link[texto do link]: Representa click em um link
put[nome do campo]: Representa inserção de valores em um campo específico          
use-valid-data: Representa o preenchimento automático de todos os campos presentes em uma página
dont-fill-out[nome do campo]: Não preenchimento de um campo             
checked[nome do campo]: Seleção de um valor em checkbox                                                
choose[nome do campo]: Seleção de valor em radio button                                                 
select-data[nome do campo]: Seleção de valor em uma lista                                                    
enable[nome do campo]: Verifica se um campo está ativo                                                  
disable[nome do campo]: Verifica se um campo está desativado
mouse-over[campo]: Posiciona o mouse sobre um objeto da página sem clicar        

* A TAG THEN, é utilizada para representar resultados de ações efetuadas no sistema, junto a ela são utilizadas as TAGs específicas da linguagem Aquila, que são as seguintes:
                                         
showed[palavra]: Verifica presença de um determinado valor na página                              
showed-title: Verifica o título de uma página                                                  
showed[valor]in[campo]: Verifica a presença de um valor em um campo específico                          
opened[página]: Verifica a abertura de uma página específica                                    


