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
<img width="1440" height="1024" alt="Tela 1 - Página de Login do Representante" src="https://github.com/user-attachments/assets/93a2ed28-6335-42fe-828a-02ddd8e1a375" />

<img width="1495" height="1024" alt="Tela 2 - Candidatos Pendentes" src="https://github.com/user-attachments/assets/ca658985-74ec-485a-b7d0-be242b70ca7d" />

<img width="1440" height="1024" alt="Tela 3 - Detalhes e Análise do Candidato" src="https://github.com/user-attachments/assets/4fd209ca-05a0-4d69-9393-ae50f914ec85" />


<img width="1440" height="1024" alt="Tela 4 - Confirmação de Aprovação" src="https://github.com/user-attachments/assets/cae181bf-357a-44aa-a9f6-e78e8461d95c" />

<img width="1440" height="1024" alt="Tela 5 - Motivo da Rejeição de Candidato" src="https://github.com/user-attachments/assets/09b235a2-6932-41b7-a472-0a81bdad7dc4" />

<img width="1440" height="1024" alt="Tela 6 - Rejeição de Candidato" src="https://github.com/user-attachments/assets/7355c111-d4ef-442e-8621-9e8ec57fd184" />

<img width="1440" height="1024" alt="Tela 7 - Recomendação de ONGs" src="https://github.com/user-attachments/assets/4e086fe2-bf19-4502-823b-2d56f2d0133c" />

<img width="1440" height="1024" alt="Tela 8 - Confirmação de Recomendação" src="https://github.com/user-attachments/assets/94c41bfc-b993-4a63-bba0-6af540f8af35" />