## 1. Introdução

### 1.1 Propósito

Este documento tem como propósito definir os requisitos funcionais e não funcionais para o desenvolvimento do Sistema Integrado de Gestão de Correção e criação de Provas.

### 1.2 Escopo

O sistema proposto visa otimizar o processo de correção e cração de Provas seja ela universitaria ou sobre concurso, fornecendo ferramentas para cadastro e gerenciamento de banco de questão, controle de nivel facil ou dificil, sistema de criação de novas questões, gerenciamento de fornecedores e clientes, além de relatórios e análises.

## 2. Requisitos Funcionais

### 2.1 Cadastro e Gerenciamento de Questões

- **RF01**: O sistema deve permitir a inclusão, edição e exclusão de Questões.
- **RF02**: O sistema deve permitir a categorização de provas, nivel fácil, médio ou difícil.
- **RF03**: O sistema deve permitir a inclusão de fotos e descrições detalhadas da questão.

### 2.2 Controle de Correção

- **RF05**: O sistema deve permitir o registro de acertos e erros da prova.
- **RF06**: O sistema deve emitir alertas para níveis de erros de questão muito estranhos.
- **RF07**: O sistema deve fornecer um histórico de evolução do aluno.

### 2.3 Sistema de Criação da Prova

- **RF08**: O sistema deve permitir a criação de uma prova diferente ou igual para turma toda.

### 2.5 Relatórios e Análises

- **RF15**: O sistema deve fornecer relatórios de acertos e erros dos alunos categorizando a questão como facil, medio ou dificil.
- **RF16**: O sistema deve permitir a análise de cada aluno individualmente e sua evolução.

## 3. Requisitos Não Funcionais

### 3.1 Usabilidade

- **RNF01**: O sistema deve possuir uma interface intuitiva e responsiva.
- **RNF02**: O sistema deve permitir uma busca rápida de peças por nome, código ou categoria.

### 3.2 Performance

- **RNF03**: O sistema deve responder rapidamente às solicitações dos usuários, sem atrasos perceptíveis.
- **RNF04**: O sistema deve ser capaz de suportar múltiplos usuários simultaneamente.

### 3.3 Segurança

- **RNF05**: O sistema deve possuir mecanismos de autenticação e autorização.
- **RNF06**: Os dados sensíveis, como informações de pagamento, devem ser criptografados.

### 3.4 Integração

- **RNF07**: O sistema deve permitir integração com sistemas de pagamento online.
- **RNF08**: O sistema deve oferecer APIs para integração com outros sistemas ou plataformas.
