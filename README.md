Inicie o projeto após seguir as seguintes instruções: crie o banco e a tabela executando o script abaixo no **phpMyAdmin** ou no **MySQL**:

```sql
CREATE DATABASE IF NOT EXISTS meu_banco
DEFAULT CHARACTER SET utf8mb4
DEFAULT COLLATE utf8mb4_general_ci;

USE meu_banco;

CREATE TABLE IF NOT EXISTS noticias (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(255) NOT NULL,
    conteudo TEXT,
    data_publicacao TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO noticias (titulo, conteudo) VALUES
('PHP: A Escolha Certa para Web', 'Conteúdo da primeira notícia...'),
('Entendendo include vs. require', 'Conteúdo da segunda notícia...'),
('Hackathon da Escola Técnica', 'As inscrições estão abertas!');
