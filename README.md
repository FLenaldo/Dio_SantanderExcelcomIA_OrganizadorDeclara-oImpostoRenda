# Dio_SantanderExcelcomIA_OrganizadorDeclara-oImpostoRenda
Ferramenta de apoio para organização, coleta e padronização de documentos necessários à Declaração de Imposto de Renda Pessoa Física (IRPF).

APP IRPF


O APP IRPF é uma planilha em Excel (com macros) criada para centralizar, organizar e validar informações essenciais antes da elaboração da declaração anual do IRPF.
A ferramenta auxilia profissionais, contadores e contribuintes a:

Coletar dados cadastrais do titular;
Agrupar informes de rendimentos bancários;
Registrar entradas mensais (holerites, bônus, freelance etc.);
Organizar comprovantes e anexos;
Minimizar erros e inconsistências na preparação da Declaração de IRPF.

Desenvolvido por FLOM.


Estrutura da Ferramenta
A planilha é organizada em 4 módulos principais:


1. Titular

Contém os dados pessoais necessários para iniciar o processo de declaração:

Nome completo
CPF
Data de nascimento
Título de eleitor
Endereço completo
CEP
Contatos (telefone, celular, email)
Cônjuge (se houver)
Indicadores:
Houve alteração de endereço?
Dependente cônjuge?
Reside no exterior?

Esta aba serve como fonte primária das informações cadastrais para a declaração.

<img width="1920" height="1052" alt="{76FC6E58-FBFE-465B-8398-42F8AB12335C}" src="https://github.com/user-attachments/assets/a3d0d6f9-bf56-4366-a43e-069ff1e2f351" />




2. Informes

Área destinada ao registro de informes de rendimentos bancários e anuais.
Para cada banco, a ferramenta captura:

Nome e código do banco
Valor atual (saldo ou movimentação relevante)
Anexo do Informe (ex: PDF do banco)
Total automático de valores preenchidos

Exemplo do arquivo analisado:

Banco Triângulo (634)
Banco VR (610)

Esta estrutura padroniza a coleta de extratos e informes, garantindo que nenhum banco seja esquecido.

<img width="1908" height="1043" alt="{E4BC998D-2192-47FC-BC43-0D3EC1923EF8}" src="https://github.com/user-attachments/assets/18702db2-7b49-4acf-bbfc-be8caa8d4e35" />



3. Notas / Entradas Mensais

Módulo voltado para entradas de renda ao longo do ano:

Campos registrados:
Data
Categoria (holerite, freelance, bônus etc.)
Valor

Exemplo presente:

Várias entradas em 02/08/2026 categorizadas como holerite, bônus e freelance.

Esta aba funciona como um controle de fluxo de rendimentos, importante para validar:

Divergências entre informes
Rendimento tributável anual
Renda variável durante meses específicos

<img width="1920" height="1045" alt="{491DBD30-35BE-4A8D-B7E3-6D0BFC568BAF}" src="https://github.com/user-attachments/assets/6f61f97b-3e06-42e4-9ee4-a7bc2a527f43" />


4. Tabela — Bancos
Base de referência com todos os códigos de bancos brasileiros organizados para facilitar o preenchimento.
Inclui instituições como:

Banco do Brasil (001)
Caixa (104)
Santander (033)
Nubank (260)
C6 Bank (336)
PicPay (380)
Bradesco (237)
BTG (208)
E dezenas de outros

Esta tabela é um repositório auxiliar, garantindo padronização na entrada.


Funcionalidades Principais

✔️ Centralização de informações do contribuinte
✔️ Registro de informes bancários com anexos
✔️ Controle mensal de rendimentos
✔️ Lista completa de bancos (lookup table)
✔️ Interface amigável com botões de navegação
✔️ Padronização para auditoria e conferência do IRPF


Fluxo Operacional Sugerido

1️⃣ Preencher dados cadastrais → aba Titular
2️⃣ Inserir informes bancários → aba Informes
3️⃣ Registrar rendimentos do ano automaticamente → aba Notas
4️⃣ Consultar códigos de banco → aba Tabela
5️⃣ Exportar anexos e enviar para contador/envio ao sistema

 
 Documentos Necessários (Checklist)

O APP IRPF facilita a organização dos seguintes documentos:

Dados do Contribuinte
CPF, título de eleitor
Endereço atualizado
Informações de dependentes

Rendimentos Tributáveis
Holerites
Informe de rendimentos de empresas
RPA / Freelance
Bônus e PLR

Rendimentos Financeiros
Informes de bancos
Informes de corretoras
Saldo de contas
Investimentos

Outros
Comprovantes de despesas dedutíveis
Documentos de bens e direitos
Documentos de dívidas e ônus reais



🔧 Requisitos Técnicos

Microsoft Excel 2016 ou superior
Macros habilitadas (.xlsm)
Permissão para abertura de anexos (.pdf)


Recursos de Excel usados pela planilha

Proteções de planilha;
hiperlink;
fórmulas somas;
Validações de dados (listas suspensas);
Formatações de número (máscaras);
Estilos de célula (galeria de estilos);
Mesclagem de células;
Tabela auxiliar (lookup)
