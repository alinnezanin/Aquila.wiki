A Execução do seu arquivo ._feature _é uma parte do _framework _aquila que está em desenvolvimento e receberá melhorias me breve, por enquanto, se faz necessário executar utilizando o terminal de seu sistema operacional. O passo a passo para efetuar a geração dos scripts via terminal será descrito a seguir.

1. Primeiramente você precisará fazer download do projeto, importar o projeto para o eclipse IDE e gerar um arquivo java executável (.jar);
2. Agora abra o terminar utilizado pelo seu sistema operacional (no caso do windows cmd);
3. Com o terminal aberto acesse o diretório aonde está contido o arquivo executável da Aquila e o arquivo .feature que contém os cenários Aquila especificador por você;

Atenção os próximos comandos devem ser executados juntos, isto é, todos formam apenas uma linha no terminal

4. Primeiramente você precisa avisar ao sistema operacional que irá efetuar a execução de um arquivo .jar, para isso utilize o comando java -jar
5. Agora você irá especificar o nome do arquivo .jar que será executado Aquila_exc.jar
6. Neste momento é aonde você vai especificar qual o seu arquivo de entrada (_feature_) e qual o seu arquivo de saída (arquivo que irá conter os _scripts_ de teste), antes do arquivo de entrada utilize o comando -i e antes do arquivo de saída o comando -o, formando então: -iteste1.feature -oAquilaBdd

7. Feito isso você precisa também especificar o nome que deseja dar para a biblioteca de funções adicionais. Esta biblioteca é utilizada quando você precisar automatizar algum teste cujo _framework _ainda não está preparado para automatizar, o comando para isso é -cbNomeDoArquivo

O conjunto de todos os comandos especificados acima deverá ficar: java -jar  Aquila_exc.jar -iteste1.feature -oAquilaBdd -cbNomeDoArquivo






