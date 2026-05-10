# ⚡ Miniguia de Estudos: Criando APIs REST com Spring Boot usando NotebookLM

![Capa do Projeto](https://img.shields.io/badge/NotebookLM-Projeto_DIO-8A2BE2?style=for-the-badge&logo=google)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=spring&logoColor=white)

## 🎯 Contexto e Objetivos

Este repositório foi criado como parte de um desafio prático da plataforma DIO, explorando o uso de Inteligência Artificial (NotebookLM do Google) como ferramenta de curadoria e aprendizagem ativa. 

**Tema Escolhido:** Arquitetura e Desenvolvimento de APIs RESTful utilizando o ecossistema Java e Spring Boot.
**Objetivos de Estudo:**
- Consolidar conceitos fundamentais do Spring Boot (Inversão de Controle, Injeção de Dependência).
- Entender o fluxo de requisições HTTP dentro de uma aplicação Spring (Controller, Service, Repository).
- Testar a capacidade da IA de extrair resumos técnicos e criar guias de estudo a partir de documentações oficiais e artigos técnicos.

---

## 📚 Curadoria de Fontes

Para alimentar o NotebookLM e garantir que a IA gerasse respostas baseadas em literatura técnica confiável, foram utilizadas as seguintes fontes:

1. **Spring Boot Reference Documentation (PDF/Link):** A documentação oficial do Spring Boot, abrangendo os conceitos de core e web.
   - *Fonte:* [Spring Official Docs](https://docs.spring.io/spring-boot/docs/current/reference/htmlsingle/)
2. **Artigo: "Building a RESTful Web Service" (Link):** Guia prático da própria Spring ensinando a criar um serviço REST do zero.
   - *Fonte:* [Spring Guides](https://spring.io/guides/gs/rest-service/)
3. **Artigo: "Spring Bean Annotations" (Link):** Material do portal Baeldung detalhando o comportamento dos Beans e anotações essenciais (`@Component`, `@Service`, etc).
   - *Fonte:* [Baeldung](https://www.baeldung.com/spring-bean-annotations)

---

## 🛠️ Engenharia de Prompts e "Cicatrizes" (Troubleshooting)

Durante a interação com o NotebookLM, o objetivo foi extrair explicações didáticas. Abaixo estão os testes de prompts e os ajustes necessários:

**Tentativa 1 (Prompt muito amplo):**
> **Prompt:** *"Me explique como o Spring Boot funciona."*
> **Resultado:** A IA gerou um texto muito longo e genérico sobre a história do framework, sem focar na parte de APIs REST que eu queria. 

**Tentativa 2 (Ajustando a granularidade - "Cicatriz"):**
> **Prompt:** *"Quais são as camadas de uma API REST no Spring Boot segundo as fontes?"*
> **Resultado:** Melhor, mas a IA misturou conceitos de banco de dados com a lógica de negócios. Faltou pedir para ela explicar a responsabilidade única de cada camada.

**Tentativa 3 (Prompt de Ouro - Refinado):**
> **Prompt:** *"Atuando como um Desenvolvedor Sênior Java, explique o padrão Controller-Service-Repository baseado nas fontes enviadas. Use analogias simples e destaque qual anotação do Spring é usada em cada camada."*
> **Resultado:** Resposta perfeita e estruturada. A IA separou as anotações (`@RestController`, `@Service`, `@Repository`) e explicou que o Controller é como o "garçom", o Service é o "cozinheiro" e o Repository é a "despensa".

---

## 📖 Miniguia de Estudo

### 1. Resumo Estruturado: O Fluxo de uma API Spring Boot
Quando uma requisição HTTP chega na nossa aplicação, ela percorre um caminho bem definido:
*   **Controller (`@RestController`):** Recebe a requisição do cliente (ex: um GET ou POST), valida os dados de entrada e repassa a tarefa para a camada de serviço.
*   **Service (`@Service`):** Onde vive a "Regra de Negócio". É aqui que a lógica complexa acontece, cálculos são feitos e validações são aplicadas antes de salvar ou buscar algo.
*   **Repository (`@Repository`):** A camada de persistência. Comunica-se diretamente com o banco de dados (geralmente usando Spring Data JPA) para realizar as operações de CRUD.

### 2. Glossário de Conceitos
*   **Injeção de Dependência (DI):** Padrão onde o próprio framework (Spring) se encarrega de criar e entregar os objetos (dependências) que uma classe precisa para funcionar, evitando o uso manual do comando `new`.
*   **Inversão de Controle (IoC):** O princípio por trás da DI. O controle sobre o fluxo do programa é transferido do desenvolvedor para o container do framework.
*   **Bean:** Qualquer objeto que seja instanciado, montado e gerenciado pelo container do Spring.
*   **Spring Data JPA:** Subprojeto do Spring que facilita a implementação de repositórios baseados em JPA, reduzindo drasticamente a quantidade de código boilerplate.

### 3. Prompts Reutilizáveis para Revisão
Sempre que precisar revisar este conteúdo no NotebookLM (ou no ChatGPT/Gemini), utilize estes prompts:

1. *"Crie um quiz de 5 perguntas de múltipla escolha focado nas diferenças entre `@Component`, `@Service` e `@Repository`, com base nos documentos enviados."*
2. *"Aja como um entrevistador técnico. Me faça uma pergunta comum em entrevistas de nível júnior sobre Injeção de Dependência no Spring Boot, espere minha resposta e depois a avalie."*
3. *"Resuma as melhores práticas para tratamento de exceções em um `@RestController` usando `@ControllerAdvice`."*

---
*Projeto desenvolvido para a trilha de aprendizagem da DIO.*