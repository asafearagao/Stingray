# Stingray
 
Sistema de gestão para escola de natação, desenvolvido em C# como aplicação desktop para Windows, com persistência em MySQL.
 
O projeto é identificado no código como **Stingray**. A interface e o instalador utilizam o nome **AquaFit**.
 
## Sobre o projeto
 
O sistema centraliza a rotina administrativa de uma escola de natação: cadastro de alunos, professores e turmas, controle de matrículas, registro de presença, geração e acompanhamento de mensalidades e envio de cobranças por WhatsApp.
 
Trata-se de um projeto acadêmico. O banco de dados é local e o acesso ao sistema é feito por usuário e senha.
 
## Funcionalidades
 
**Acesso**
 
- Criação da primeira conta na primeira execução e autenticação por usuário e senha.
- Alteração do nome de usuário e da senha da conta pelo menu de configurações.
- Senhas armazenadas como hash PBKDF2 (SHA-256, 600.000 iterações) com salt individual.
**Dashboard**
 
- Totais de alunos, professores e turmas.
- Próximas aulas, com opção de remarcação.
- Alunos inativos e reposições pendentes, com agendamento da reposição.
- Atalho para pagamentos em aberto.
**Alunos**
 
- Cadastro, edição e exclusão, com filtros por nome, turma, professor e situação.
- Ficha de matrícula com dados pessoais, endereço e responsável.
- Validação de CPF (dígitos verificadores) e de telefone (10 ou 11 dígitos).
- Preenchimento de rua, bairro e cidade a partir do CEP, por consulta ao serviço ViaCEP.
- Registro da matrícula com dia de vencimento da mensalidade.
**Professores**
 
- Cadastro com CREF, pesquisa por nome, CREF e telefone, e exclusão.
- Consulta das turmas de cada professor.
**Turmas**
 
- Cadastro com modalidade, dia da semana, horário de início e de fim, capacidade, valor mensal e professor responsável.
- Filtros por modalidade e dia da semana.
- Gerenciamento dos participantes, restrito a matrículas ativas e limitado à capacidade da turma.
**Presença**
 
- Chamada por turma e data, com as situações Presente, Ausente e Justificado.
- Justificativas antecipadas, agendamento de reposição e remarcação de aula.
- Inativação automática de matrículas conforme regra configurável: quantidade de últimas aulas consideradas e percentual máximo de faltas não justificadas. Os valores padrão no banco são 10 aulas e 30%.
**Pagamentos**
 
- Geração de mensalidades por competência para as matrículas ativas, com valor correspondente à soma dos valores mensais das turmas da matrícula.
- Filtros por período de vencimento, aluno e situação (Pago, Pendente ou Atrasado). A situação Atrasado é calculada para mensalidades pendentes vencidas.
- Registro de pagamento.
- Remoção automática de mensalidades pagas há mais de seis meses.
**Cobrança por WhatsApp**
 
- Integração opcional, ativada em Configurações, que automatiza o WhatsApp Web por meio do Selenium, utilizando Google Chrome ou, na falha deste, Microsoft Edge.
- Prazo de cobrança configurável em dias após o vencimento (padrão de 4 dias, limite de 365).
- Mensagem destinada ao próprio aluno, quando maior de idade, ou ao responsável, quando menor.
- O envio é liberado somente por ação do usuário, pelo botão WhatsApp da mensalidade, ou durante o encerramento do aplicativo com o WhatsApp conectado.
- Cada envio é registrado na tabela `whatsapp_envio`, com no máximo um registro por mensalidade.
**Transferência de dados**
 
- Geração de pacote com o instalador e uma cópia do banco de dados (exportada com `mysqldump`) para instalação em outro computador.
- Cópia apenas do instalador.
**Relatórios**
 
- A tela de relatórios possui seleção de período e a estrutura de indicadores (receita, presença média e alunos ativos) e gráficos. No código atual, os indicadores não estão vinculados a uma fonte de dados e o botão de exportação não possui ação associada.
## Tecnologias utilizadas
 
| Componente | Detalhe |
| :---- | :---- |
| Linguagem | C# |
| Plataforma | .NET Framework 4.7.2, Windows Forms |
| Banco de dados | MySQL |
| Acesso a dados | MySqlConnector 2.6.2 (comandos SQL parametrizados) |
| Automação do WhatsApp Web | Selenium.WebDriver e Selenium.Support 4.51.0 |
| Consulta de CEP | API ViaCEP (`https://viacep.com.br/ws/`) |
| Distribuição | Pacote Windows Installer (`AquaFit.msi`) |
 
## Estrutura do projeto
 
```
.
├── AquaFit.msi                  Instalador (aplicativo e instância privada do MySQL)
├── CriarBanco.sql               Script de criação do banco (versão na raiz)
├── LICENSE
└── Stingray/
    ├── Stingray.sln
    ├── Stingray.csproj
    ├── App.config               Porta(s) do MySQL (chave MySqlPorts)
    ├── Program.cs               Ponto de entrada
    ├── BancoDeDados/            Conexão, credencial, hash de senha, scripts SQL
    │   ├── CriarBanco.sql
    │   └── Migracoes/
    ├── Entidades/               Modelos de domínio (Aluno, Professor, Turma, ...)
    ├── Repositorios/            Acesso ao MySQL
    ├── Servicos/                Regras de negócio e integrações
    ├── Formularios/             Telas Windows Forms
    ├── Componentes/             Controles visuais personalizados
    ├── DadosTela/               Objetos de transporte de dados para as telas
    ├── Propriedades/
    └── Assets/                  Ícone e imagens
```
 
A aplicação segue a organização em camadas **Formulários → Serviços → Repositórios → Conexão com o banco**. As telas acessíveis pelo menu lateral são Dashboard, Professores, Turmas, Alunos, Pagamentos, Presença, Relatórios e Configurações.
 
## Banco de dados
 
O sistema utiliza MySQL, com o banco `teste_projeto` (charset `utf8mb4`). Os parâmetros de conexão estão definidos em `Stingray/BancoDeDados/Conexao.cs`:
 
| Parâmetro | Valor |
| :---- | :---- |
| Servidor | `127.0.0.1` |
| Porta | Definida em `App.config`, chave `MySqlPorts` (padrão `3307`; aceita lista separada por vírgulas) |
| Banco | `teste_projeto` |
| Usuário | `stingray_app` |
| Senha | Lida do Gerenciador de Credenciais do Windows (alvo `AquaFit.Stingray.MySql`, usuário `stingray_app`) |
 
A senha não é armazenada em arquivos de configuração. Se a credencial não existir, o aplicativo informa o erro na inicialização.
 
### Esquema
 
O script `Stingray/BancoDeDados/CriarBanco.sql` cria o banco e as tabelas de forma independente (`IF NOT EXISTS`) e inclui os ajustes de estrutura e índices aplicados ao longo do desenvolvimento. O script `Stingray/BancoDeDados/Migracoes/20261119_ControleWhatsApp.sql` cria a tabela `whatsapp_envio` em bancos já existentes.
 
| Grupo | Tabelas |
| :---- | :---- |
| Pessoas | `pessoa`, `endereco`, `telefone`, `aluno`, `responsavel`, `aluno_responsavel`, `professor` |
| Turmas e matrículas | `turma`, `matricula`, `turma_matricula` |
| Aulas e frequência | `ocorrencia_aula`, `remarcacao_aula`, `reposicao`, `frequencia` |
| Financeiro | `mensalidade` |
| Configurações | `configuracao_frequencia`, `configuracao_whatsapp` |
| Integração | `whatsapp_envio` |
| Segurança | `usuario` |
 
### Diagrama EER
 
<img width="1594" height="944" alt="img_eer" src="https://github.com/user-attachments/assets/236cac36-67de-4757-9e8e-6cdb9e6e0c0d" />

 
*Aluno, responsável e professor são papéis de `pessoa`, compartilhando a mesma chave primária. As tabelas `configuracao_whatsapp`, `configuracao_frequencia` e `usuario` não possuem relacionamentos, pois armazenam configurações e dados de acesso do sistema.*
 
As chaves estrangeiras utilizam `ON DELETE RESTRICT`.
 
## Pré-requisitos
 
- Windows com .NET Framework 4.7.2 ou superior.
- Google Chrome ou Microsoft Edge, apenas para a cobrança por WhatsApp.
- Acesso à internet, para a consulta de CEP (ViaCEP) e para o WhatsApp Web.
Para compilar a partir do código-fonte, também são necessários:
 
- Visual Studio com a carga de trabalho de desenvolvimento para desktop com .NET.
- Servidor MySQL acessível em `127.0.0.1`, na porta configurada.
## Instalação e execução
 
### Instalador
 
1. Baixe o arquivo `AquaFit.msi` da raiz do repositório e execute-o.
2. O instalador copia o aplicativo, configura uma instância privada do MySQL e cria o banco de dados. Pode ser solicitada autorização administrativa.
3. Abra o AquaFit pelo atalho criado. Na primeira execução, informe o nome de usuário e a senha da conta de acesso.
Os dados do banco ficam separados dos arquivos do aplicativo, em ProgramData. A desinstalação remove o aplicativo e os componentes do MySQL e preserva os arquivos de dados.
 
Para instalar em outro computador com os dados existentes, utilize o pacote gerado em Configurações, na seção Transferência de Dados.
 
### A partir do código-fonte
 
1. Clone o repositório:
```sh
git clone https://github.com/asafearagao/Stingray.git
```
 
2. Crie o banco de dados na instância MySQL (ajuste a porta conforme a configuração):
```sh
mysql -h 127.0.0.1 -P 3307 -u root -p < Stingray/BancoDeDados/CriarBanco.sql
```
 
3. Crie o usuário `stingray_app` com acesso ao banco `teste_projeto` e registre a senha dele no Gerenciador de Credenciais do Windows, com o alvo e o usuário esperados pelo aplicativo:
```bat
cmdkey /generic:AquaFit.Stingray.MySql /user:stingray_app /pass:SENHA_DO_USUARIO
```
 
4. Se a instância MySQL utilizar outra porta, altere a chave `MySqlPorts` em `Stingray/App.config`.
5. Abra `Stingray/Stingray.sln` no Visual Studio, restaure os pacotes NuGet, compile e execute.
Na primeira execução, o aplicativo solicita a criação da conta de acesso.
 
## Autores e colaboradores
 
Colaboradores identificados no histórico do repositório:
 
| Usuário GitHub | Perfil |
| :---- | :---- |
| asafearagao | [https://github.com/asafearagao](https://github.com/asafearagao) |
| Matheus-Oliveiraa | [https://github.com/Matheus-Oliveiraa](https://github.com/Matheus-Oliveiraa) |
| pedrosarur | [https://github.com/pedrosarur](https://github.com/pedrosarur) |
| lmacrifilho-prog | [https://github.com/lmacrifilho-prog](https://github.com/lmacrifilho-prog) |
 
## Licença
 
Distribuído sob a licença GNU General Public License v3.0. Consulte o arquivo [LICENSE](LICENSE).
 
