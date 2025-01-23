## DESAFIO 02 - PROJETO INTEGRADOR  

**INTEGRANTES**  
- [Alan Bruno de Melo Rosa](https://github.com/alanbrunoscience)  
- [Fernando H. Lana de Oliveira](https://github.com/loslanas)  
- [Gabriela de Andrade Leão Teixeira](https://github.com/gaba-teixeira)  
- [Isis Yume Okamoto Shimoosako](https://github.com/iyumw)  
- [João Henrique Almeida Cerqueira da Silva](https://github.com/Jhacss)  
- [Lia Noemi Matsubara](https://github.com/liamatsubara)  
- [Samuel dos Santos Francisco](https://github.com/Samuel-1210)  

---
### ESCOPO DO PROJETO  

**Nome do Projeto**: BoraAí 

### 1. Modelo do Projeto  
Aplicativo de Caronas Compartilhadas 

### 2. Descrição do Projeto  
O BoraAí é uma plataforma de caronas compartilhadas que conecta pessoas que desejam viajar juntas. Com funcionalidades intuitivas, os usuários podem cadastrar veículos, criar ou buscar viagens e se conectar de forma segura e confiável com outros viajantes que compartilham o mesmo trajeto.
---

### 3. Tecnologias Utilizadas  
| Item                      | Tecnologia         |
|---------------------------|--------------------|
| **Servidor**              | Node.js           |
| **Linguagem de Programação** | TypeScript        |
| **Framework**             | Nest.js           |
| **ORM**                   | TypeORM           |
| **Banco de dados**        | MySQL             |

---

# Documentação do Sistema de Viagens

## Visão Geral

O sistema permite que motoristas cadastrem viagens e que usuários possam buscar e reservar viagens de forma simples e eficiente.

---

## 1. Cadastro de Motoristas

### Campos obrigatórios:

- **Nome** (`nome`)
- **E-mail** (`email`)
- **Senha** (`senha`)
- **Foto** (`foto`)
- **CPF** (`cpf`)
- **Endereço** (`endereco`)
- **Número de telefone** (`numero_telefone`)
- **Data de Nascimento** (`data_nascimento`)
- **Tipo de Usuário** (`tipo_usuario`)

Após o cadastro, o motorista terá acesso a duas opções:

- **Cadastrar uma Viagem**
- **Embarcar em uma Viagem**

---

## 2. Cadastro de Viagem (Motorista)

### Campos obrigatórios:

- **Local de Partida** (`local_partida`)
- **Horário de Partida** (`horario_partida`)
- **Data de Partida** (`data_partida`)
- **Local de Destino** (`local_destino`)
- **Distância** (`distancia`) *(via API externa)*
- **Velocidade Média** (`vel_media`) *(via API externa)*
- **Duração** (`duracao`) *(calculada pela distância e velocidade média)*
- **Preço por assento** (`preco`)
- **Selecionar o carro**

O motorista será vinculado como o **"Anfitrião"** da viagem.

---

## 3. Busca de Viagem (Usuário/Motorista)

### Campos de busca:

- **Local de Partida** - Endpoint: `findByPartida` *(geo localização futura)*
- **Local de Destino** - Endpoint: `findByDestino`
- **Horário de Partida** - Endpoint: `findByHoraPartida` *(implementação futura)*
- **Data de Partida** - Endpoint: `findByDataPartida` *(implementação futura)*

Se houver viagens disponíveis, o usuário pode selecionar e agendar. A viagem ficará disponível até **1 dia antes** da data programada.

---

## 4. Cadastro de Usuário Comum

Os usuários comuns devem realizar o cadastro inicial com os seguintes dados:

- **Nome** (`nome`)
- **E-mail** (`email`)
- **Senha** (`senha`)
- **Foto** (`foto`)
- **CPF** (`cpf`)
- **Endereço** (`endereco`)
- **Número de telefone** (`numero_telefone`)
- **Data de Nascimento** (`data_nascimento`)
- **Tipo de Usuário** (`tipo_usuario`)

Após o cadastro, terá acesso à busca de viagens.

---

## 5. Entidade-Relacionamento (ER)

### Principais entidades:

- **Usuário** (Motorista ou Passageiro)
- **Viagem**
- **Carro**
- **Reserva**

---

## 6. Diagramas UML

- **Diagrama de Casos de Uso** - Mostra as interações entre usuários e funcionalidades.
- **Diagrama de Classes** - Define a estrutura de dados do sistema.
- **Diagrama de Sequência** - Mostra o fluxo das operações.

---

## 7. API Endpoints

### Motorista:

- `POST /motorista/cadastro` - Cadastro de motorista
- `POST /motorista/viagem` - Cadastro de viagem
- `GET /motorista/viagens` - Listagem de viagens cadastradas

### Passageiro:

- `POST /usuario/cadastro` - Cadastro de usuário
- `GET /viagens/busca` - Busca de viagens
- `POST /viagens/reserva` - Reserva de assento

---

## 8. Tecnologias Utilizadas

- **Backend:** Node.js / Express
- **Banco de Dados:** PostgreSQL
- **Frontend:** React.js
- **Autenticação:** JWT
- **APIs Externas:** Google Maps API (distância e velocidade)

---

## 9. Futuros Recursos

- Implementação de geolocalização
- Melhorias na interface do usuário
- Algoritmo de sugestão de viagens baseado em preferências

---

## 10. Instruções para Deploy

1. Clone o repositório: `git clone <repo-url>`
2. Instale dependências: `npm install`
3. Configure variáveis de ambiente
4. Rode a aplicação: `npm start`

---

