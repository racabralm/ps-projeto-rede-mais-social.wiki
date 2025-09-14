# Cenário: UC002 - Solicita Afiliação

**Responsável:** Rafael Moreira

## Descrição do Cenário
Este cenário descreve o processo pelo qual um voluntário solicita sua afiliação à plataforma da Rede Mais Social. O fluxo principal envolve o candidato informar e-mail e CPF/CNPJ, preencher formulários de identificação e perfil, aceitar os termos de compromisso e validar seu e-mail.

## Lista de Classes Candidatas

* **Voluntario:**
    * **Descrição:** Representa o candidato que está solicitando a afiliação, podendo ser uma pessoa física ou jurídica. Esta classe armazenará informações de identificação como nome, e-mail, CPF ou CNPJ, endereço e profissão.

* **SolicitacaoAfiliação:**
    * **Descrição:** Representa o processo de solicitação em si[cite: 200]. [cite_start]Esta classe guardaria o estado (status) atual da solicitação, como "Aguardando Validação", "Aguardando Aprovação" ou "Bloqueado"[cite: 203, 210]. Ela se relaciona diretamente com um `Voluntario`.

* **PerfilVoluntario:**
    * **Descrição:** Armazena as informações sobre o perfil, habilidades e interesses do voluntário[cite: 203]. É uma classe separada para manter estes dados organizados e associados ao `Voluntario`.

* **Certidao:**
    * **Descrição:** Representa as certidões negativas de probidade administrativa e ineligibilidade que são exigidas para voluntários que são pessoas jurídicas (CNPJ).

* **TermoDeCompromisso:**
    * **Descrição:** Representa o termo de compromisso com as diretrizes da plataforma que o voluntário precisa aceitar para continuar com o processo de afiliação.

## Protótipo (Sequência de Telas)
*Aguardando elaboração do protótipo.*