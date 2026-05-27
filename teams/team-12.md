# Team 12 — Módulo de Horários

## Integrantes

- Roger Eduardo de Almeida Carvalho

---

# Descrição

Módulo responsável por armazenar os horários das aulas e fornecer consultas como: horários por turma, por professor, por sala, além de verificar conflitos de horário.

---

# CREATE TABLE

```sql
-- (Opcional) Usar um banco de dados específico
CREATE DATABASE IF NOT EXISTS trabalho_horarios;
USE trabalho_horarios;

-- Remover tabelas se existirem (ordem correta: primeiro as que têm FK)
DROP TABLE IF EXISTS horarios;
DROP TABLE IF EXISTS turmas;
DROP TABLE IF EXISTS disciplinas;
DROP TABLE IF EXISTS professores;
DROP TABLE IF EXISTS salas;

-- Criar tabelas auxiliares
CREATE TABLE turmas (
    id INT PRIMARY KEY,
    nome VARCHAR(50) NOT NULL
);

CREATE TABLE disciplinas (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE professores (
    id INT PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);

CREATE TABLE salas (
    id INT PRIMARY KEY,
    numero VARCHAR(10) NOT NULL
);

-- Criar tabela principal de horários
CREATE TABLE horarios (
    id INT AUTO_INCREMENT PRIMARY KEY,
    dia_semana VARCHAR(20) NOT NULL,
    hora_inicio TIME NOT NULL,
    hora_fim TIME NOT NULL,
    turma_id INT NOT NULL,
    disciplina_id INT NOT NULL,
    professor_id INT NOT NULL,
    sala_id INT NOT NULL,
    FOREIGN KEY (turma_id) REFERENCES turmas(id),
    FOREIGN KEY (disciplina_id) REFERENCES disciplinas(id),
    FOREIGN KEY (professor_id) REFERENCES professores(id),
    FOREIGN KEY (sala_id) REFERENCES salas(id)
);
```
---

# INSERT INTO

```sql
-- Inserir dados nas tabelas auxiliares
INSERT INTO turmas (id, nome) VALUES
(1, 'Turma A'),
(2, 'Turma B');

INSERT INTO disciplinas (id, nome) VALUES
(1, 'Matemática'),
(2, 'Português'),
(3, 'História'),
(4, 'Geografia');

INSERT INTO professores (id, nome) VALUES
(1, 'Carlos Silva'),
(2, 'Ana Souza'),
(3, 'José Oliveira');

INSERT INTO salas (id, numero) VALUES
(1, '101'),
(2, '102'),
(3, '103'),
(4, '104');

-- Inserir horários de exemplo
INSERT INTO horarios (dia_semana, hora_inicio, hora_fim, turma_id, disciplina_id, professor_id, sala_id)
VALUES 
('Segunda', '08:00:00', '10:00:00', 1, 1, 1, 1),
('Segunda', '10:00:00', '12:00:00', 1, 2, 2, 2),
('Terça',   '13:00:00', '15:00:00', 1, 3, 1, 3),
('Quarta',  '08:00:00', '10:00:00', 2, 1, 1, 1),
('Quinta',  '14:00:00', '16:00:00', 1, 4, 3, 4);
```

---

# CONSULTAS SQL

## SELECT *

```sql
SELECT * FROM horarios;
```

---

## SELECT COM WHERE

```sql
SELECT * FROM horarios
WHERE turma_id = 1;
```

---

## SELECT COM ORDER BY

```sql
SELECT * FROM horarios
ORDER BY FIELD(dia_semana, 'Segunda', 'Terça', 'Quarta', 'Quinta', 'Sexta'), hora_inicio;

```

---

# JOIN

```sql
SELECT 
    h.dia_semana, 
    h.hora_inicio, 
    h.hora_fim,
    d.nome AS disciplina,
    p.nome AS professor,
    s.numero AS sala
FROM horarios h
JOIN disciplinas d ON h.disciplina_id = d.id
JOIN professores p ON h.professor_id = p.id
JOIN salas s ON h.sala_id = s.id
WHERE h.turma_id = 1
ORDER BY FIELD(h.dia_semana, 'Segunda', 'Terça', 'Quarta', 'Quinta', 'Sexta'), h.hora_inicio;
```

---

# Screenshots
<img width="1499" height="1024" alt="BANCO_de_DADOS_1" src="https://github.com/user-attachments/assets/1ed70a55-0ce8-4ea3-b511-a75722b637ab" />
<img width="1511" height="1038" alt="BANCO_de_DADOS_2" src="https://github.com/user-attachments/assets/25dd20d9-522f-4c84-b4da-2f924ec1b9cb" />
