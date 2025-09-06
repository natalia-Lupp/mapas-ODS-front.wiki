# Objetivo

Este banco de dados foi projetado para registrar o consumo de água nos diversos blocos da faculdade, permitindo o monitoramento e análise do consumo  em comparação com os valores recomendados (consumo sugerido por acionamento).

## Imagem Ilustrativa

<img width="1027" height="467" alt="image" src="https://github.com/user-attachments/assets/907b293c-b350-402e-8f50-a8048be9bbad" />


## Tabelas Criadas
### 1. usuario

Armazena os usuários do sistema, incluindo administradores (masters) e usuários comuns.

Campos:

id (PK): Identificador único do usuário.

nome: Nome do usuário.

is_master: Indica se o usuário é master (1) ou não (0).

### 2. bloco

Representa os blocos físicos da faculdade.

Campos:

id (PK): Identificador único do bloco.

nome: Nome do bloco (único em todo o campus).

obs: Observações gerais.


### 3. unidade_consumo

Representa locais de consumo dentro dos blocos (ex.: Banheiro, Laboratório).

Campos:

id (PK): Identificador único da unidade de consumo.

nome: Nome da unidade (ex.: "Banheiro").

id_bloco (FK): Referência ao bloco onde a unidade está localizada.

### 4. consumidor_unidade_consumo

Armazena os dispositivos que consomem água dentro de cada unidade de consumo (ex.: torneiras, vasos sanitários).

Campos:

id (PK): Identificador único do consumidor.

nome: Nome do consumidor (ex.: "Torneira 1").

consumo_por_acionamento: Consumo recomendado (em litros) por acionamento, conforme manual.

id_unidade_consumo (FK): Unidade de consumo à qual pertence.

### 5. registro_consumo

Registra o consumo real de cada dispositivo em um determinado período.

Campos:

id (PK): Identificador único do registro.

data: Data do registro do consumo.

id_usuario (FK): Usuário responsável pelo registro.

id_consumidor_unidade_consumo (FK): Dispositivo (consumidor) relacionado ao consumo.

consumo_consumidor: Consumo real registrado (em litros).

## Relacionamentos

bloco → unidade_consumo: Um bloco pode ter várias unidades de consumo.

unidade_consumo → consumidor_unidade_consumo: Cada unidade pode ter vários dispositivos consumidores.

consumidor_unidade_consumo → registro_consumo: Cada dispositivo pode gerar vários registros de consumo.

usuario → registro_consumo: Cada registro é associado a um usuário (quem registrou).

Motivações do Modelo

Consumo sugerido x real: O campo consumo_por_acionamento permite comparar valores recomendados pelo manual com o consumo real registrado.
Escalabilidade: A estrutura permite incluir novos blocos, unidades e dispositivos sem refatorar o banco.