# 1. Estrutura do Banco de Dados

Crie um banco de dados com as seguintes tabelas:

Usuários:
```sql
CREATE TABLE usuarios (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    nome TEXT NOT NULL,
    email TEXT NOT NULL UNIQUE,
    senha TEXT NOT NULL
);
```

Contatos:
```sql
CREATE TABLE contatos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    usuario_id INTEGER NOT NULL,
    nome TEXT NOT NULL,
    telefone_encriptado TEXT NOT NULL,
    email_encriptado TEXT NOT NULL,
    FOREIGN KEY (usuario_id) REFERENCES usuarios (id)
);
```

# 2. Autenticação de Usuários

Implemente um sistema de registro e login.

- Registro:
  - Receba o nome, email e senha do usuário.
  - Criptografe a senha usando uma biblioteca como bcrypt.

- Login:
  - Valide as credenciais do usuário.
  - Utilize um token de sessão (JWT) ou cookies para manter o usuário autenticado.

# 3. Criptografia de Dados Sensíveis

Implemente a criptografia dos dados dos contatos.

- Nas operações de CRUD (Criar, Ler, Atualizar, Deletar), use uma biblioteca de criptografia, como o Crypto ou o CryptoJS.
- Ao salvar um contato, criptografe o telefone e o e-mail.

Exemplo de criptografia: 
```javascript
const crypto = require('crypto');

function encriptar(texto) {
    const chave = crypto.randomBytes(32); // Chave para criptografia
    const iv = crypto.randomBytes(16); // Vetor de inicialização
    const cipher = crypto.createCipheriv('aes256', chave, iv);
    
    let resultado = cipher.update(texto, 'utf8', 'hex');
    resultado += cipher.final('hex');
    
    return {
        iv: iv.toString('hex'),
        encryptedData: resultado,
        chave: chave.toString('hex')  // Não esquecer de armazenar a chave de forma segura
    };
}
```

# 4. Desbloqueio com Senha

Para permitir que o usuário visualize as informações sensíveis:

- Crie uma função que demande a senha para descriptografar os dados. Compare a senha inserida com a origem e, se estiver correta, use a chave para descriptografar os dados.

# 5. Exemplo de Implementação

Aqui está um esboço de como seria a implementação em Node.js com Express:

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const bcrypt = require('bcrypt');
const { encriptar, decriptar } = require('./crypto'); // Supondo que você tenha uma função de decriptação

const app = express();
app.use(bodyParser.json());

app.post('/register', (req, res) => {
    const { nome, email, senha } = req.body;
    const hash = bcrypt.hashSync(senha, 10);
    // Salvar no banco de dados
});

app.post('/login', (req, res) => {
    // Validar credenciais
});

app.post('/contatos', (req, res) => {
    const { usuarioId, nome, telefone, email } = req.body;
    const telefoneCripto = encriptar(telefone);
    const emailCripto = encriptar(email);
    // Salvar telefoneCripto e emailCripto no banco
});

app.get('/contatos', (req, res) => {
    // Listar contatos do usuário
    // Desbloquear se a senha estiver correta
});
```

# 6. Considerações de Segurança

- Use HTTPS para todas as comunicações.
- Armazene as chaves e senhas de forma segura (por exemplo, em um cofre).
- Valide todas as entradas para proteger contra injeções SQL e outros ataques.
