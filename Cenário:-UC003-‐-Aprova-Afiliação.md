**Responsável:** Bruna Maia

## Descrição do Cenário
Este cenário detalha o processo de aprovação de afiliação realizado por um representante da Rede Mais Social. O fluxo principal inclui a busca por candidatos pendentes, análise das informações, aprovação ou rejeição, definição do perfil do voluntário e recomendação de ONGs parceiras.

## Lista de Classes Candidatas (Revisada)

* **RepresentanteRMS:**
    * **Descrição:** Representa o usuário da Rede Mais Social responsável por avaliar solicitações de afiliação e emitir recomendações de ONGs. Possui nome e e-mail como principais atributos.

* **Solicitacao:**
    * **Descrição:** Representa o pedido de afiliação feito por um voluntário. Armazena o status e a data da solicitação. É avaliada pelo RepresentanteRMS.

* **Recomendacao:**
    * **Descrição:** Representa a recomendação feita pelo RepresentanteRMS após a avaliação de uma solicitação. Indica a data da recomendação e referencia a ONG sugerida.

* **Voluntario:**
    * **Descrição:** Representa o indivíduo cadastrado no sistema, podendo ser Pessoa Física ou Pessoa Jurídica. Armazena dados pessoais e de contato.

* **PessoaFisica:**
    * **Descrição:** Subclasse de Voluntario. Representa indivíduos com CPF, senha e data de criação. Pode representar uma Pessoa Jurídica.

* **PessoaJuridica:**
    * **Descrição:** Subclasse de Voluntario. Representa entidades com CNPJ, senha e data de criação. Pode ser representada por uma Pessoa Física.

* **ONG:**
    * **Descrição:** Representa organizações parceiras cadastradas na plataforma. Armazena nome, descrição, capacidade e necessidades.

* **Campanha:**
    * **Descrição:** Representa campanhas promovidas por ONGs. Contém informações como nome, descrição, período e local.

* **Vaga:**
    * **Descrição:** Representa uma oportunidade de trabalho ou voluntariado dentro de uma campanha. Possui título, descrição e requisitos.

* **PerfilVaga:**
    * **Descrição:** Define o perfil ideal de um candidato à vaga, listando as habilidades e interesses requeridos.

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

## Diagrama de Classes do Cenário

![DiagramaClasses](https://github.com/user-attachments/assets/d6daf4be-4a2c-4df4-a6cb-5a4d10b560c1)

## Diagrama de Classes do Cenário (Revisado)

<img width="1210" height="673" alt="Captura de tela 2025-10-26 170142" src="https://github.com/user-attachments/assets/8c5a27a4-9085-44cb-b5c3-6d9108c146c3" />

**Observação:** Substituição da imagem por versão em melhor resolução

## Diagrama de Sequência 

<img width="1919" height="832" alt="Captura de tela 2025-10-26 190851" src="https://github.com/user-attachments/assets/0eb22401-18a9-492a-96ab-d239b65a69ac" />

**Observação:** Substituição da imagem por versão em melhor resolução

**Link do Diagrama de Sequência**

Imagem: https://drive.google.com/file/d/1e0O2q-IhJXYaHYSofGB029DkrrZdfVtb/view?usp=sharing

Drawio: https://drive.google.com/file/d/184wqt1cmnGoTrWAToMy9prLuz89LokNQ/view?usp=drive_link

## Diagrama de Classes de Projeto

<img width="10000" height="920" alt="Captura de tela 2025-10-26 202655" src="https://github.com/user-attachments/assets/0bed2304-6609-40b1-bdbe-8475275e1f30" />

<img width="2014" height="1088" alt="Diagrama de Classes de Projeto UC003 drawio" src="https://github.com/user-attachments/assets/62f109b2-9861-41c3-8c04-6544a86d3b3d" />

<img width="2014" height="1088" alt="Diagrama de Classes de Projeto UC003 drawio" src="https://github.com/user-attachments/assets/0a0d4b9c-b751-4afb-84bc-6cab3eb98e68" />

**Observação:** Substituição da imagem por versão em melhor resolução

**Link do Diagrama de Classes de Projeto**

Imagem: https://drive.google.com/file/d/1XBEAwMYV2bvkD_ESHtnc9BvuFnFkZTzL/view?usp=drive_link

Drawio: https://drive.google.com/file/d/1TA-Mdpdg1kzJouKicSAGQIATbeNe1ZvY/view?usp=drive_link