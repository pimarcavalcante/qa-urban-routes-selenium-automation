# Automação de Testes: Urban Routes

Automação de testes de ponta a ponta (E2E) para o serviço de transporte **Urban Routes**, desenvolvida durante o bootcamp de QA da TripleTen. O projeto valida o fluxo completo do usuário, da definição da rota até a solicitação de um táxi com preferências específicas.

## Objetivo

Automatizar o fluxo de pedido de táxi para garantir que as funcionalidades críticas do aplicativo funcionem de forma confiável e possam ser reexecutadas a qualquer momento, reduzindo o esforço de testes de regressão manuais.

## Resultado

- 8 testes automatizados desenvolvidos, cobrindo o fluxo completo de pedido de táxi
- Execução dos testes com Pytest, com a arquitetura organizada em Page Object Model (separação entre localizadores, ações e dados de teste)
- Projeto aprovado na revisão da TripleTen

## Tecnologias Utilizadas

- **Linguagem:** Python
- **Framework de testes:** Pytest
- **Automação de navegador:** Selenium WebDriver
- **Padrão de projeto:** Page Object Model (POM)
- **Controle de versão:** Git e GitHub
- **IDE:** PyCharm

## Casos de Teste Automatizados

1. Definição da rota (endereços de origem e destino)
2. Seleção do plano "Comfort"
3. Preenchimento do número de telefone com código de confirmação por SMS
4. Adição de cartão de crédito
5. Comentário para o motorista
6. Pedido de cobertor e lenços
7. Pedido de 2 sorvetes
8. Solicitação do táxi e verificação da janela modal de busca de carro

## Estrutura do Projeto

- `main.py`: classe de testes executada pelo Pytest, com setup e teardown
- `pages.py`: Page Object `UrbanRoutesPage`, com localizadores e métodos de interação
- `data.py`: dados de teste (endereços, telefone, cartão, mensagem) e URL do servidor
- `helpers.py`: funções auxiliares, como verificação do servidor e recuperação do código SMS
- `requirements.txt`: dependências do projeto

## Como Executar

1. Clone este repositório:
   `git clone https://github.com/pimarcavalcante/qa-urban-routes-selenium-automation.git`
2. Instale as dependências:
   `pip install -r requirements.txt`
3. Inicie o servidor do Urban Routes na plataforma da TripleTen e cole a URL gerada na constante `URBAN_ROUTES_URL`, em `data.py`
   *(aplicativo de estudo, acessível apenas para alunos do bootcamp)*
4. Execute os testes:
   `pytest main.py`
   
## O que aprendi

- Estruturar testes automatizados com o padrão Page Object Model
- Escrever localizadores confiáveis (ID, CLASS_NAME, XPATH) e tratar esperas de elementos com Selenium
- Organizar testes com Pytest (setup e teardown de classe)
- Separar dados de teste do código de teste
- Usar Git e GitHub para versionar o projeto

## Melhorias Possíveis

- Adicionar cenários negativos (por exemplo, cartão inválido e telefone fora do formato)
- Gerar relatório de execução em HTML
- Parametrizar os testes com diferentes massas de dados
- Executar os testes automaticamente com GitHub Actions

