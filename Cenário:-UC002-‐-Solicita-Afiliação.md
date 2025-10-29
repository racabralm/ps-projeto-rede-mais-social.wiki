**Responsável:** Rafael Moreira

## Descrição do Cenário
Este cenário descreve o processo pelo qual um voluntário solicita sua afiliação à plataforma da Rede Mais Social. O fluxo principal envolve o candidato informar e-mail e CPF/CNPJ, preencher formulários de identificação e perfil, aceitar os termos de compromisso e validar seu e-mail.

## Lista de Classes Candidatas (Revisada)

* **Entidade:**
    * **Descrição:** Classe abstrata que representa a generalização de Pessoa Física ou Jurídica. Armazena atributos comuns.
* **PessoaFisica:**
    * **Descrição:** Subclasse de Entidade. Representa um indivíduo, armazenando dados como CPF, nome e data de nascimento.
* **PessoaJuridica:**
    * **Descrição:** Subclasse de Entidade. Representa uma organização, armazenando dados como CNPJ e razão social.
* **Candidato:**
    * **Descrição:** Representa o interessado em se afiliar. Mantém o status do processo e se refere a uma `Entidade` (Pessoa Física ou Jurídica).
* **Afiliacao:**
    * **Descrição:** Representa o processo de afiliação associado a um `Candidato`. Guarda o status geral da afiliação (ex: "Aguardando Validação", "Aguardando Aprovação"). Contém o registro do aceite do termo.
* **Perfil:**
    * **Descrição:** Representa o perfil do `Candidato`, agrupando suas Habilidades e Interesses.
* **Habilidade:**
    * **Descrição:** Representa uma habilidade específica declarada pelo `Candidato` em seu `Perfil`.
* **Interesse:**
    * **Descrição:** Representa uma área de interesse declarada pelo `Candidato` em seu `Perfil`.
* **Termo:**
    * **Descrição:** Representa o documento (versão e texto) do termo de compromisso que precisa ser aceito.
* **AceiteTermo:**
    * **Descrição:** Registra o ato do `Candidato` aceitar um `Termo` específico durante o processo de `Afiliacao`. Guarda data e status do aceite. É composto por Itens de Termo.
* **ItemTermo:**
    * **Descrição:** Representa um item específico (cláusula, seção) dentro do `Termo` que foi objeto do `AceiteTermo`. *(Detalhes a refinar se necessário)*.
* **Certidao:**
    * **Descrição:** Representa as certidões negativas que são exigidas para candidatos do tipo `PessoaJuridica`.

## Protótipo (Sequência de Telas)

A seguir, a sequência de telas que representa o fluxo de solicitação de afiliação.

**[Clique aqui para acessar o protótipo interativo no Figma](https://www.figma.com/proto/hBw5YiMsCSVOqnkx93MiAj/Rede-Mais-Social---UC002?node-id=0-1&t=HYIrbUCS1OmNUKdT-1)**

---

**Imagens das Telas:**

<img width="1440" height="1024" alt="Tela 1 - Início " src="https://github.com/user-attachments/assets/6286dd50-a6f6-4ee1-8857-145c70a1a239" />
<img width="1440" height="1024" alt="Tela 2 - Identificação " src="https://github.com/user-attachments/assets/f9152f9f-6148-48dc-b30a-8d2604e0ce51" />
<img width="1440" height="1024" alt="Tela 3 - Formulário de Perfil" src="https://github.com/user-attachments/assets/8f994af0-6156-482a-8460-234f6bb494a9" />
<img width="1440" height="1024" alt="Tela 4 - Termo de Compromisso " src="https://github.com/user-attachments/assets/d5d58734-8a83-4298-9dff-4d6badff8740" />
<img width="1440" height="1024" alt="Tela 5 - Mensagem de Validação de E-mail" src="https://github.com/user-attachments/assets/40cae32b-2496-48f5-a01d-9c84393affd2" />
<img width="1440" height="1024" alt="Tela 6 - Mensagem de Confirmação Final" src="https://github.com/user-attachments/assets/c7f14e5b-d2bd-4fdc-b7dc-bde8ccff880e" />

---

## Diagrama de Classes do Cenário

<img width="850" height="500" alt="DiagramaUC002" src="https://github.com/user-attachments/assets/091d959a-caf2-4a0b-b1e2-70ba778ad142" />

## Diagrama de Classes do Cenário (Revisado)

<img width="850" height="570" alt="Screenshot 2025-10-25 at 10 09 29 PM" src="https://github.com/user-attachments/assets/a3dff83a-64d6-422f-9184-73952405186b" />

## Diagrama de Sequência 

<img width="1206" height="570" alt="Screenshot 2025-10-25 at 10 10 57 PM" src="https://github.com/user-attachments/assets/85449800-4e95-4210-a3ac-b73b346387ac" />

## Diagrama de Classes de Projeto

<img width="838" height="565" alt="Screenshot 2025-10-25 at 10 12 11 PM" src="https://github.com/user-attachments/assets/af66f546-542e-4ebc-9122-760964fb6d3a" />

## Modelo Entidade Relacionamento


<img width="1348" height="923" alt="MER_DER - UC002 drawio (1)" src="https://github.com/user-attachments/assets/f1cf9364-56f1-472d-a7b6-2acbec6b778d" />

## Script de Construção do Banco de dados

```sql
-- Script de Construção do Banco de dados correspondente ao MER UC002
-- Sintax de PostgreSQL

-- Tabela para PessoaFisica (baseado na hierarquia)
CREATE TABLE PessoaFisica (
    id SERIAL PRIMARY KEY,
    cpf VARCHAR(14) UNIQUE NOT NULL, -- CPF deve ser unico e obrigatorio
    nome VARCHAR(255) NOT NULL,
    data_nascimento DATE,
    sexo CHAR(1)
);

-- Tabela para PessoaJuridica (baseado na hierarquia)
CREATE TABLE PessoaJuridica (
    id SERIAL PRIMARY KEY,
    cnpj VARCHAR(18) UNIQUE NOT NULL, -- CNPJ deve ser unico e obrigatorio
    razao_social VARCHAR(255) NOT NULL
);

-- Tabela Candidato (liga-se a PessoaFisica OU PessoaJuridica)
CREATE TABLE Candidato (
    id SERIAL PRIMARY KEY,
    data DATE NOT NULL DEFAULT CURRENT_DATE, -- data da candidatura, default hoje
    status VARCHAR(50) NOT NULL,
    pessoa_fisica_id INT UNIQUE, -- chave estrangeira opcional, mas unica se preenchida
    pessoa_juridica_id INT UNIQUE, -- chave estrangeira opcional, mas unica se preenchida
    -- restrição para garantir que apenas um ID de pessoa seja preenchido
    CONSTRAINT chk_tipo_pessoa CHECK (
        (pessoa_fisica_id IS NOT NULL AND pessoa_juridica_id IS NULL) OR
        (pessoa_fisica_id IS NULL AND pessoa_juridica_id IS NOT NULL)
    ),
    FOREIGN KEY (pessoa_fisica_id) REFERENCES PessoaFisica(id),
    FOREIGN KEY (pessoa_juridica_id) REFERENCES PessoaJuridica(id)
);

-- Tabela Afiliacao (ligada ao Candidato)
CREATE TABLE Afiliacao (
    id SERIAL PRIMARY KEY,
    data DATE NOT NULL DEFAULT CURRENT_DATE,
    status VARCHAR(50) NOT NULL,
    candidato_id INT NOT NULL UNIQUE, -- uma afiliacao por candidato (1:1)
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id)
);

-- Tabela Perfil (ligado ao Candidato)
CREATE TABLE Perfil (
    id SERIAL PRIMARY KEY,
    descricao TEXT,
    candidato_id INT NOT NULL UNIQUE, -- em perfil por candidato (1:1)
    FOREIGN KEY (candidato_id) REFERENCES Candidato(id)
);

-- Tabela Habilidade (ligada ao Perfil)
CREATE TABLE Habilidade (
    id SERIAL PRIMARY KEY,
    data DATE, -- pode ser data de aquisicao/registro?
    status VARCHAR(50), -- status da habilidade
    nome_habilidade VARCHAR(100) NOT NULL, -- Anome para a habilidade
    perfil_id INT NOT NULL,
    FOREIGN KEY (perfil_id) REFERENCES Perfil(id) ON DELETE CASCADE -- se o perfil for deletado, as habilidades somem
);

-- Tabela Interesse (ligada ao Perfil)
CREATE TABLE Interesse (
    id SERIAL PRIMARY KEY,
    data DATE, -- data de registro
    status VARCHAR(50), -- tatus do interesse
    nome_interesse VARCHAR(100) NOT NULL, -- nome para o interesse
    perfil_id INT NOT NULL,
    FOREIGN KEY (perfil_id) REFERENCES Perfil(id) ON DELETE CASCADE -- se o perfil for deletado, os interesses somem
);

-- Tabela Termo
CREATE TABLE Termo (
    id SERIAL PRIMARY KEY,
    versao VARCHAR(20) NOT NULL,
    texto TEXT NOT NULL,
    creation_date_time TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP -- data/hora da criação do termo
);

-- Tabela AceiteTermo (ligada a Afiliacao e Termo)
CREATE TABLE AceiteTermo (
    id SERIAL PRIMARY KEY,
    data DATE NOT NULL DEFAULT CURRENT_DATE,
    status VARCHAR(50) NOT NULL,
    afiliacao_id INT NOT NULL UNIQUE, -- um aceite por afiliacao (1:0..1)
    termo_id INT NOT NULL,
    FOREIGN KEY (afiliacao_id) REFERENCES Afiliacao(id),
    FOREIGN KEY (termo_id) REFERENCES Termo(id)
);

-- Tabela ItemTermo (ligada ao AceiteTermo)
CREATE TABLE ItemTermo (
    id SERIAL PRIMARY KEY,
    aceite_termo_id INT NOT NULL,
    descricao_item TEXT, -- exemplo de coluna adicional
    FOREIGN KEY (aceite_termo_id) REFERENCES AceiteTermo(id) ON DELETE CASCADE -- itens somem se o aceite for deletado
);

-- Tabela Certidao (ligada a PessoaJuridica)
CREATE TABLE Certidao (
    id SERIAL PRIMARY KEY,
    tipo VARCHAR(100) NOT NULL,
    arquivo BYTEA, -- tipo BYTEA no PostgreSQL para BLOB
    pessoa_juridica_id INT NOT NULL,
    FOREIGN KEY (pessoa_juridica_id) REFERENCES PessoaJuridica(id)
);