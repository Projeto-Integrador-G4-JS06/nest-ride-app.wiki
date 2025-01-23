## DESAFIO 02 - PROJETO INTEGRADOR  

**INTEGRANTES**  
- [Alan Bruno de Melo Rosa](https://github.com/alanbrunoscience)  
- [Fernando H. Lana de Oliveira](https://github.com/loslanas)  
- [Gabriela de Andrade Leão Teixeira](https://github.com/gaba-teixeira)  
- [Isis Yume Okamoto Shimoosako](https://github.com/iyumw)  
- [João Henrique Almeida Cerqueira da Silva](https://github.com/Jhacss)  
- [Lia Noemi Matsubara](https://github.com/liamatsubara)  
- [Samuel dos Santos Francisco](https://github.com/Samuel-1210)  
<br>

---

<br>

### ESCOPO DO PROJETO  
<br>

**Nome do Projeto**: BoraAí 
<br>

### 1. Modelo do Projeto  
<br>
Aplicativo de Caronas Compartilhadas 
<br>

### 2. Descrição do Projeto  
<br>
O BoraAí é uma plataforma de caronas compartilhadas que conecta pessoas que desejam viajar juntas. Com funcionalidades intuitivas, os usuários podem cadastrar veículos, criar ou buscar viagens e se conectar de forma segura e confiável com outros viajantes que compartilham o mesmo trajeto.


### 3. Tecnologias Utilizadas 
<br> 

| Item                      | Tecnologia         |
|---------------------------|--------------------|
| **Servidor**              | Node.js           |
| **Linguagem de Programação** | TypeScript        |
| **Framework**             | Nest.js           |
| **ORM**                   | TypeORM           |
| **Banco de dados**        | MySQL             |

<br>

---

# Documentação do Sistema de Viagens

## Visão Geral
<br>
O sistema permite que motoristas cadastrem viagens e que usuários possam buscar e reservar viagens de forma simples e eficiente.
<br>



## 1. Cadastro de Motoristas


### Campos obrigatórios:

- **Nome** (`nome`);
- **E-mail** (`email`);
- **Senha** (`senha`);
- **Foto** (`foto`);
- **CPF** (`cpf`);
- **Endereço** (`endereco`);
- **Número de telefone** (`numero_telefone`);
- **Data de Nascimento** (`data_nascimento`);
- **Tipo de Usuário** (`tipo_usuario`).
<br>
Após o cadastro, o motorista terá acesso a duas opções:
<br>

- **Cadastrar uma Viagem;**
- **Embarcar em uma Viagem.**
<br>

---

<br>

## 2. Cadastro de Viagem (Motorista)

### Campos obrigatórios:
<br>

- **Local de Partida** (`local_partida`);
- **Horário de Partida** (`horario_partida`);
- **Data de Partida** (`data_partida`);
- **Local de Destino** (`local_destino`);
- **Distância** (`distancia`);
- **Velocidade Média** (`vel_media`);
- **Duração** (`duracao`); 
- **Preço por assento** (`preco`);
- **Selecionar o carro**.
<br>

O motorista será vinculado como o **"Anfitrião"** da viagem.
<br>

---

<br>

## 3. Busca de Viagem (Usuário/Motorista)

### Campos de busca:
<br>

- **Local de Partida**;  
- **Local de Destino**;
- **Horário de Partida**;
- **Data de Partida**. 
<br>

Se houver viagens disponíveis, o usuário pode selecionar e agendar. A viagem ficará disponível até **1 dia antes** da data programada.
<br>

---

<br>

## 4. Cadastro de Usuário Comum
<br>

Os usuários comuns devem realizar o cadastro inicial com os seguintes dados:
<br>

- **Nome** (`nome`);
- **E-mail** (`email`);
- **Senha** (`senha`);
- **Foto** (`foto`);
- **CPF** (`cpf`);
- **Endereço** (`endereco`);
- **Número de telefone** (`numero_telefone`);
- **Data de Nascimento** (`data_nascimento`);
- **Tipo de Usuário** (`tipo_usuario`).
<br>

Após o cadastro, terá acesso à busca de viagens.
<br>

---

<br>

## 5. Diagrama Entidade-Relacionamento (DER)

### Principais entidades:
<br>

![image](https://github.com/user-attachments/assets/cf9e7ac1-42d9-4709-b062-f58e628e99b7)

<br>

---


## 6. Diagrama UML
<br>


``` mermaid
classDiagram
    class Usuario {
        - id: number
        - nome_completo: string
        - email: string
        - senha: string
        - cpf: string
        - data_nascimento: Date
        - foto: string
        - numero_telefone: string
        - tipo_usuario: string
        - endereco: string
        - criado_em: Date
        - atualizado_em: Date
        - viagem: Viagem[]
        + create(usuario: Usuario): Promise<Usuario>
        + findAll(): Promise<Usuario[]>
        + findById(id: number): Promise<Usuario>
        + findByNome(nome:string): Promise<Usuario[]>
        +findByEmail(email: string): Promise<Usuario | undefined>
        + update(usuario: Usuario): Promise<Usuario>
        + validarIdade((dataNascimento: string | Date, idadeMinima: number = 18)

    }

    class Veiculo {
        - id: number
        - modelo: string
        - placa: string
        - marca: string
        - ano: number
        - cor: string
        - tipo: string
        - foto: string
        - tipo_combustivel: string
        - num_assentos: number
        - capacidade: number
        - itens: string
        - disponibilidade: boolean
        - criadoEm: Date
        - atualizadoEm: Date
        - viagem: Viagem[]
        + create(veiculo: Veiculo): Promise<Veiculo> 
        + findById(id: number): Promise<Veiculo>
        + findByModelo(modelo: string): Promise<Veiculo[]>
        + findAll(): Promise<Veiculo[]>
        + findAllAvailable(disponibilidade: boolean): Promise<Veiculo[]>
        + update(veiculo: Veiculo): Promise<Veiculo>
        + delete(id: number): Promise<DeleteResult>


        
    }

    class Viagem {
        - id: number
        - local_partida: string
        - horario_partida: string
        - data_partida: string
        - local_destino: string
        - distancia: number
        - vel_media: number
        - duracao: number
        - preco: number
        - usuario_id: number
        - veiculo_id: number
        - criadoEm: Date
        - atualizadoEm: Date
        + create(viagem: Viagem): Promise<Viagem>
        + findAll(): Promise<Viagem[]>
        + findById(id: number): Promise<Viagem>
        + findByDestino(local_destino: string): Promise<Viagem[]>
        + findByDestino(local_destino: string): Promise<Viagem[]>
        + update(viagem: Viagem): Promise<Viagem>
        + delete(id: number): Promise<DeleteResult>
        +  calcularDuracao(distancia: number, vel_media: number): number
        + formatarDuracao(segundosTotais: number): string
        + validarData(data_partida:Date): boolean
        
        
    }

    Usuario "1" --> "n" Viagem : 
    Viagem "n" --> "1" Usuario : 
   Veiculo "1" --> "n" Viagem 
   Viagem "n" --> "1" Veiculo

```
---

<br>

## 7. Futuros Recursos
<br>

- Implementação de geolocalização;
- Melhorias na interface do usuário;
- Algoritmo de sugestão de viagens baseado em preferências.
<br>

---

<br>

## 8. Instruções para Build
<br>

1. Clone o repositório: `git clone <repo-url>`;
2. Instale dependências: `npm install`;
3. Configure variáveis de ambiente;
4. Rode a aplicação: `npm run start:dev`.
<br>

---

