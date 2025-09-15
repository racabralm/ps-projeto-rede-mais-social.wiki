**Responsável:** Bruna Maia

## Descrição do Cenário
Este cenário detalha o processo de aprovação de afiliação realizado por um representante da Rede Mais Social. O fluxo principal inclui a busca por candidatos pendentes, análise das informações, aprovação ou rejeição, definição do perfil do voluntário e recomendação de ONGs parceiras.

## Lista de Classes Candidatas

* **RepresentanteRedeMaisSocial:**
    * **Descrição:** Representa o usuário da Rede Mais Social que tem permissão para aprovar ou rejeitar afiliações. Esta classe deve ter atributos como nome, e-mail e as credenciais de login para a plataforma.

* **AprovacaoAfiliação:**
    * **Descrição:** Representa o processo de aprovação ou rejeição de uma solicitação. O sistema muda o status do candidato para "aprovado" ou "rejeitado" e armazena o status, a data e o responsável pela aprovação. Esta classe poderia ter um atributo para o status (por exemplo, "Aprovado", "Rejeitado") e uma relação com a classe `SolicitacaoAfiliação` para registrar o histórico de cada processo.

* **RecomendacaoONG:**
    * **Descrição:** Esta classe seria responsável por armazenar a lista de ONGs e campanhas recomendadas para um voluntário após a aprovação de sua afiliação. Ela teria uma relação com as classes `Voluntario` e `ONG`

* **ONG:**
    * **Descrição:** Representa as Organizações Não Governamentais parceiras da Rede Mais Social. Embora não seja o foco principal do seu cenário, o representante precisa visualizar e relacionar os voluntários a elas. Essa classe pode conter informações como nome, descrição, capacidade e necessidades.

## Protótipo (Sequência de Telas)

A seguir, a sequência de telas que representa o fluxo de solicitação de afiliação.

**[Clique aqui para acessar o protótipo interativo no Figma](https://www.figma.com/proto/ysn5RjYUiqY61tcLrg5NhC/Rede-Mais-Social---UC003?node-id=1-2&p=f&t=npbYSDedFXyk8j9Q-0&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A2)**

---

**Imagens das Telas:**

*Cole aqui as imagens arrastando e soltando os arquivos*