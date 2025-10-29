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

## Diagrama de Sequência 

<img width="1370" height="589" alt="Screenshot 2025-10-26 at 8 42 50 PM" src="https://github.com/user-attachments/assets/892d3910-20ba-4f8c-b142-750208a40283" />

## Diagrama de Classes de Projeto

<img width="1185" height="648" alt="Screenshot 2025-10-26 at 8 42 27 PM" src="https://github.com/user-attachments/assets/a828df4f-8931-4d7a-b1e5-ae76a5e700e3" />

## Modelo Entidade Relacionamento

<img width="1368" height="881" alt="MER_DER - UC003 drawio" src="https://github.com/user-attachments/assets/20d58fea-afe7-4c37-b573-7a92f7fe82c7" />

## Script de Construção do Banco de dados

```sql
-- Script de Construção do Banco de dados correspondente ao MER UC003
-- Sintax de PostgreSQL

-- Tabelas da hierarquia de Pessoa (são necessárias para Voluntario)
CREATE TABLE pessoaFisica (
    id SERIAL PRIMARY KEY,
    cpf VARCHAR(14) UNIQUE NOT NULL,
    senha_hash VARCHAR(255),
    data_criacao DATE DEFAULT CURRENT_DATE,
    ativo BOOLEAN DEFAULT TRUE
);

CREATE TABLE pessoaJuridica (
    id SERIAL PRIMARY KEY,
    cnpj VARCHAR(18) UNIQUE NOT NULL,
    senha_hash VARCHAR(255), -- idem senha_hash
    data_criacao DATE DEFAULT CURRENT_DATE,
    ativo BOOLEAN DEFAULT TRUE
);

-- Tabela Voluntario (liga-se a PessoaFisica OU PessoaJuridica)
CREATE TABLE Voluntario (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE, -- email do voluntário é único
    endereco VARCHAR(255),
    profissao VARCHAR(100),
    sexo CHAR(1),
    data_nascimento DATE,
    pessoa_fisica_id INT UNIQUE, -- FK opcional e única
    pessoa_juridica_id INT UNIQUE, -- FK opcional e única
    CONSTRAINT chk_voluntario_tipo_pessoa CHECK (
        (pessoa_fisica_id IS NOT NULL AND pessoa_juridica_id IS NULL) OR
        (pessoa_fisica_id IS NULL AND pessoa_juridica_id IS NOT NULL) OR
        -- permite Voluntario sem link direto, se a ligação for apenas conceitual no MER
        (pessoa_fisica_id IS NULL AND pessoa_juridica_id IS NULL)
    ),
    FOREIGN KEY (pessoa_fisica_id) REFERENCES pessoaFisica(id),
    FOREIGN KEY (pessoa_juridica_id) REFERENCES pessoaJuridica(id)
);

-- Tabela RepresentanteRMS
CREATE TABLE RepresentanteRMS (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL, -- email deve ser unico e obrigatorio
    senha_hash VARCHAR(255) NOT NULL
);

-- Tabela Solicitacao
CREATE TABLE Solicitacao (
    id SERIAL PRIMARY KEY,
    status VARCHAR(50) NOT NULL,
    data_solicitacao DATE NOT NULL,
    voluntario_id INT NOT NULL, -- FK obrigatória para Voluntario (N:1)
    representante_avaliador_id INT, -- FK opcional para RepresentanteRMS (N:1)
    FOREIGN KEY (voluntario_id) REFERENCES Voluntario(id),
    FOREIGN KEY (representante_avaliador_id) REFERENCES RepresentanteRMS(id)
);

-- Tabela Recomendacao
CREATE TABLE Recomendacao (
    id SERIAL PRIMARY KEY,
    data_recomendacao DATE NOT NULL,
    representante_rms_id INT NOT NULL, -- FK obrigatória para RepresentanteRMS (N:1)
    voluntario_id INT NOT NULL, -- FK obrigatória para Voluntario (N:1)
    FOREIGN KEY (representante_rms_id) REFERENCES RepresentanteRMS(id),
    FOREIGN KEY (voluntario_id) REFERENCES Voluntario(id)
);

-- Tabela ONG
CREATE TABLE ONG (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    descricao TEXT,
    capacidade VARCHAR(255),
    necessidades TEXT
);

-- Tabela Associativa para Recomendacao <-> ONG (N:N)
CREATE TABLE Recomendacao_ONG (
    recomendacao_id INT NOT NULL,
    ong_id INT NOT NULL,
    PRIMARY KEY (recomendacao_id, ong_id), -- chave primária composta
    FOREIGN KEY (recomendacao_id) REFERENCES Recomendacao(id) ON DELETE CASCADE, -- se a recomendação some, o link some
    FOREIGN KEY (ong_id) REFERENCES ONG(id) ON DELETE CASCADE -- se a ONG some, o link some
);

-- Tabela Campanha (ligada a ONG)
CREATE TABLE Campanha (
    id SERIAL PRIMARY KEY,
    nome VARCHAR(255) NOT NULL,
    descricao TEXT,
    periodo VARCHAR(100),
    local VARCHAR(255),
    ong_id INT NOT NULL, -- FK obrigatória para ONG (N:1)
    FOREIGN KEY (ong_id) REFERENCES ONG(id) ON DELETE CASCADE -- campanhas somem se a ONG for deletada
);

-- Tabela Vaga (ligada a Campanha)
CREATE TABLE Vaga (
    id SERIAL PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    descricao TEXT,
    requisitos TEXT,
    campanha_id INT NOT NULL, -- FK obrigatória para Campanha (N:1)
    FOREIGN KEY (campanha_id) REFERENCES Campanha(id) ON DELETE CASCADE -- vagas somem se a campanha for deletada
);

-- Tabela perfilVaga (ligada a Vaga)
CREATE TABLE perfilVaga (
    id SERIAL PRIMARY KEY,
    habilidades_req TEXT,
    interesses_req TEXT,
    vaga_id INT NOT NULL UNIQUE, -- FK obrigatória e única (relação 1:1)
    FOREIGN KEY (vaga_id) REFERENCES Vaga(id) ON DELETE CASCADE -- perfil some se a Vaga for deletada
);
