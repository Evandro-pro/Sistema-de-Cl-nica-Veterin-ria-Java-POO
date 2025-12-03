# Sistema-de-Cl-nica-Veterin-ria-Java-POO
Sistema simples de Clínica Veterinária em Java, usando POO (encapsulamento, herança e polimorfismo), ArrayList, for-each e JOptionPane. Permite cadastrar animais e médicos, listar registros e calcular serviços.
Sistema de Clínica Veterinária – Java POO
Projeto acadêmico utilizando Encapsulamento, Herança, Polimorfismo, ArrayList, For-Each e JOptionPane
📌 Descrição Geral do Projeto

Este projeto simula um sistema simples de Clínica Veterinária, permitindo:

Cadastrar animais

Cadastrar médicos veterinários

Criar serviços (Consulta Veterinária ou Banho e Tosa)

Calcular preço final dos serviços

Exibir notificações

Exibir listagens

O principal objetivo é aplicar os conteúdos estudados de Programação Orientada a Objetos (POO), combinados com estrutura de dados e interface simples via JOptionPane.

Conceitos trabalhados no projeto

✔️ Encapsulamento
✔️ Herança
✔️ Polimorfismo
✔️ Classes e Objetos
✔️ Interfaces
✔️ ArrayList
✔️ Laço for-each
✔️ JOptionPane

🧩 Estrutura do Projeto
ClinicaVeterinaria/
│
├── Interface/
│   └── Clinica.java
│
├── Heranca/
│   ├── Servico.java
│   ├── ConsultaVeterinaria.java
│   └── BanhoTosa.java
│
├── Model/
│   ├── Animal.java
│   └── Medico.java
│
├── Gerenciamento/
│   └── GerenciamentoClinica.java
│
├── Main/
│   └── Main.java
│
└── README.md

📚 Explicação das Classes
1. Interface – Clinica.java

Define métodos obrigatórios que todo serviço da clínica deve possuir:

cadastrarAnimal()

cadastrarMedico()

banhoTosa()

enviarNotificacao()

notificar()

Serve como contrato para garantir a padronização das subclasses.

2. Classe Abstrata – Servico.java

Representa a estrutura básica de qualquer serviço da clínica.

Contém:

Atributos de animal

Atributos do veterinário

Métodos getters e setters (encapsulamento)

Métodos abstratos a serem implementados pelas subclasses:

calcularPrecoFinal()

cadastrarAnimal()

cadastrarMedico()

banhoTosa()

notificar()

enviarNotificacao()

Demonstra herança e polimorfismo.

3. ConsultaVeterinaria.java

Especialização da classe Servico.

Implementa:

cálculo do preço final da consulta

cadastro de animal e veterinário via JOptionPane

sobrescrita de métodos da superclasse (polimorfismo)

4. BanhoTosa.java

Outra subclasse de Servico.

Implementa:

Preço baseado no porte do animal

Taxa extra para animais exóticos

Lógica específica do serviço de banho e tosa

Polimorfismo ao sobrescrever métodos da classe mãe

5. Animal.java

Representa o animal da clínica.

Atributos:

nome

idade

número de doses de vacina

porte

animal exótico

Aplicação direta de encapsulamento com getters e setters.

6. Medico.java

Representa o veterinário.

Atributos:

nome

CRM

Inclui validações simples e uso de getters/setters.

7. GerenciamentoClinica.java

Responsável por:

Guardar ArrayList de animais

Guardar ArrayList de médicos

Métodos para listar tudo usando for-each

Demonstra uso correto de coleções.

8. Main.java

Controla o fluxo do programa utilizando:

JOptionPane para exibir o menu

Estrutura de repetição while

Seleção via switch-case

Criação de objetos das classes

Menu no formato:

1 - Cadastrar Animal
2 - Cadastrar Médico
3 - Criar Consulta Veterinária
4 - Criar Banho e Tosa
5 - Listar Animais
6 - Listar Médicos
7 - Sair

▶️ Como Executar
No IntelliJ IDEA:

Abra o IntelliJ

Clique em File > Open

Selecione a pasta do projeto

Abra o arquivo Main.java

Clique em Run ▶

👨‍🎓 Objetivo Acadêmico

Projeto desenvolvido dentro da competência:

Java Básico com POO

Sob orientação do professor:

👨‍🏫 David Victor
👥 Integrantes do Grupo

Evandro Bezerra

Gustavo Cândido

Matheus Rodrigues

Rafael Ernesto

💬 Conclusão

Este projeto é ideal para aprender e praticar:

Estruturação de projetos Java

Pilares da POO

Uso de classes abstratas e interfaces

Polimorfismo entre serviços diferentes

Manipulação de ArrayList

Aplicações simples com interface JOptionPane
