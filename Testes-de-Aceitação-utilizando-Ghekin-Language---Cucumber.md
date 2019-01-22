# Let's Start
**Passo 1 - Instalar plug-in do Cucumber no Eclipse**
* No Eclipse, clique em **Help**->**Eclipse Marketplace**. No campo *Find* escreva *Cucumber*. Instale o Cucumber Eclipse Plugin. Na data que escrevemos esta Wiki, este plug-in estava na versão 0.0.23.201811220126

**Passo 2 - Criando o projeto no Eclipse**
* No Eclipse, baixe o master do Projeto e crie um branch chamado: **CucumberEx002**.
> Como criar o projeto no Eclipse?
> Clique com o botão direito no **Project Explorer**, no menu de contexto clique em **Import**, escolha a opção **Project from Git** e clique em **Next**. Na sequência, escolha a opção **Clone URI**.No campo **URI** informe: https://github.com/ernanics/bankapp-GherkinLanguage.git. Clique em **Next**, **Next**, **Next**.
>
> Feito o clone do repositório, selecione a opção **Import using the New Project wizard** e clique em **Finish**
>
> No **Project Wizard** selecione a opção **Java Project** e clique em **Next**.
>
> Desmarque a opção **Use default location** e preencha o campo **Location** com o caminho onde o Eclipse fez o clone do projeto Git, por exemplo: C:\Users\username\git\bankapp-GherkinLanguage automaticamente o campo **Project name** será preenchido com bankapp-GherkinLanguage. Clique em **Finish**
>
> No **Project Explorer**, clique com o botão direito sobre o projeto. No menu de contexto clique em: **Build Path** -> **Configure Build Path**. Verifique se a Library JUnit está adicionado ao projeto, se não estiver: Clique em **Add Library**, selecione **JUnit**, clique em **Next** e selecione **JUnit4**. Verifique também se todos os **jars** da pasta **dependencies** do projeto também estão no build path. Para isso, clique em **Add JARSs...**, abra a pasta **dependencies** do projeto **bankapp-GherkinLanguage** e verifique que todos os jars já estão no build path.
>
> Finalizada a configuração, faça um **clean** no projeto (**Project**-> **Clean**).
>
> Agora clique com o botão direito sobre o projeto. No menu de contexto acione: **Team**->**Switch To**->**New Branch...**
>
> Preencha o campo **Branch name** com **CucumberEx002** e clique em **Finish**
>
> Pronto! O Projeto está configurado e você está trabalhando no seu próprio branch.

**Passo 3 - Execução de Testes**
* Dentro de **src/test/java** procure o package **br.ufsc.cucumber**, clique com o botão direito sobre o arquivo **TestRunner.java** e selecione a opção  **Run As**->**jUnit**

**Passo 4 - Codificação do Glue Code**
* Quando você executou os steps no Passo 3, o sistema retornou um erro de que estes steps não estavam codificado. Então, copie a saída do console e implemente o glue code e execute os testes novamente. Faça ajustes até que todos os testes sejam executados com sucesso.

Mais informações em: https://github.com/douglashiura/us-uid/wiki