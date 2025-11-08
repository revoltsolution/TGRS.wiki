# 🗺️ Sumário (Índice)

Clique nos links para navegar diretamente para a seção desejada.

* [**📅 Sprint 2**](#📅-sprint-2)

    * [🚀 US01 – Importar relações CSV](#🚀-us01--importar-relações-csv)
    * [🚀 US03 – Associar aluno e orientador](#🚀-us03--associar-aluno-e-orientador)
* [**📅 Sprint 3**](#📅-sprint-3)

    * [💡 US07 – Status de conclusão dos portfólios](#💡-us07--status-de-conclusão-dos-portfólios)
    * [🚀 US04 – Envio de seção pelo aluno](#🚀-us04--envio-de-seção-pelo-aluno)
    * [🚀 US05 – Correção e feedback das seções](#🚀-us05--correção-e-feedback-das-seções)
    * [🛠️ US02 – Atualização automática CSV](#🛠️-us02--atualização-automática-csv)
    * [🛠️ US06 – Histórico de revisões](#🛠️-us06--histórico-de-revisões)
    * [💡 US08 – Geração automática do TG em Markdown](#💡-us08--geração-automática-do-tg-em-markdown)

---

# 📅 Visão Geral das Sprints

## 📅 Sprint 2 <a id="📅-sprint-2"></a>

### 🚀 US01 – Importar relações CSV <a id="🚀-us01--importar-relações-csv"></a>

**Prioridade:** Alta

**Requisitos:** RF01 · RF02 · RF03

**Status:** ✅ **Concluído**

Como administrador, quero importar um arquivo CSV com as relações entre alunos e professores orientadores para agilizar o cadastro e evitar retrabalho manual.

**Critérios de Aceitação:**
* **DoD:** Deve haver uma funcionalidade onde faça o envio do arquivo CSV para o sistema.
* **DoR:** O professor da matéria de TG, ao logar possui um campo para envio do CSV com as relações entre orientadores-alunos.



### 🚀 US03 – Associar aluno e orientador <a id="🚀-us03--associar-aluno-e-orientador"></a>

**Prioridade:** Alta

**Requisitos:** RF03 · RF06

**Status:** ✅ **Concluído**

Como professor-orientador, quero associar um aluno a um professor orientador para formalizar a orientação do portfólio, reduzindo atrasos e evitando gastos extras.

**Critérios de Aceitação:**
* **DoD:** Ao fazer o upload do CSV deve haver as relações entre alunos-orientadores.
* **DoR:** O aluno na tela perfil consegue visualizar o seu orientador e o orientador consegue visualizar o seu aluno na tela alunos.



---

## 📅 Sprint 3 <a id="📅-sprint-3"></a>

### 💡 US07 – Status de conclusão dos portfólios <a id="💡-us07--status-de-conclusão-dos-portfólios"></a>

**Prioridade:** Baixa

**Requisitos:** RF09 · RF10

**Status:** ⚪ **Não iniciado**

Como professor de disciplina, quero visualizar o status de conclusão dos portfólios para identificar quais alunos já finalizaram todas as seções.

**Critérios de Aceitação:**
* **DoD:** Deve haver algum indicador de progresso da seção ou do TG.
* **DoR:** Na tela TG haverá um campo onde uma barra de progresso indica o valor de quanto o aluno avançou ou foi aprovado dentro da seção.



### 🚀 US04 – Envio de seção pelo aluno <a id="🚀-us04--envio-de-seção-pelo-aluno"></a>

**Prioridade:** Alta

**Requisitos:** RF04 · RF06

**Status:** 🟠 **Em execução**

Como aluno, quero enviar uma seção do meu TG para o orientador revisar e dar feedback, economizando tempo e reduzindo custos com correções.

**Critérios de Aceitação:**
* **DoD:** Existem campos para o aluno preencher e um botão para envio de sua versão da seção.
* **DoR:** A tela possui campos que cumprem os requisitos do material TG Portifólio, onde o aluno preenche suas informações e realiza o envio da sua seção ao clicar no botão enviar.



### 🚀 US05 – Correção e feedback das seções <a id="🚀-us05--correção-e-feedback-das-seções"></a>

**Prioridade:** Alta

**Requisitos:** RF05 · RF06

**Status:** 🟠 **Em execução**

Como orientador, quero corrigir e registrar feedback em cada seção enviada pelo aluno para acompanhar sua evolução.

**Critérios de Aceitação:**
* **DoD:** O professor consegue visualizar o envio da seção e aprovar/reprovar.
* **DoR:** O professor consegue visualizar os campos do envio da seção, aprovar/reprovar cada campo e enviar comentários em relação ao que foi reprovado.



### 🛠️ US02 – Atualização automática CSV <a id="🛠️-us02--atualização-automática-csv"></a>

**Prioridade:** Média

**Requisitos:** RF03 · RF06

**Status:** ⚪ **Não iniciado**

Como administrador, quero atualizar automaticamente as relações entre alunos e professores ao importar um novo CSV, garantindo que o sistema reflita sempre a situação mais recente da turma.

**Critérios de Aceitação:**
* **DoD:** O professor da matéria de TG consegue atualizar as relações entre alunos-professores.
* **DoR:** O professor da matéria de TG tem um campo onde faz o upload do arquivo CSV e atualiza as relações.



### 🛠️ US06 – Histórico de revisões <a id="🛠️-us06--histórico-de-revisões"></a>

**Prioridade:** Média

**Requisitos:** RF07 · RF08

**Status:** ⚪ **Não iniciado**

Como professor-orientador, quero visualizar o histórico de revisões de cada seção para acompanhar a evolução do trabalho, evitando desperdício de tempo e garantindo melhor eficácia.

**Critérios de Aceitação:**
* **DoD:** Deve haver minimamente a seção enviada, data/hora e informações do feedback.
* **DoR:** O aluno e orientador poderá ver o histórico de devolutivas na lateral direita da tela seção da seção correspondente (seção 1, 2 e etc).



### 💡 US08 – Geração automática do TG em Markdown <a id="💡-us08--geração-automática-do-tg-em-markdown"></a>

**Prioridade:** Baixa

**Requisitos:** RF11 · RF12

**Status:** ⚪ **Não iniciado**

Como aluno, quero gerar automaticamente o TG final em formato Markdown (MD) para entregar de acordo com o padrão exigido pela instituição.

**Critérios de Aceitação:**
* **DoD:** Um botão gera o arquivo em .MD.
* **DoR:** Na tela TG, o aluno terá um botão onde poderá gerar automaticamente todo seu portifólio.