Aqui está um README.md profissional para o teu projeto Node com npm run dev e auto start no Windows 👇


---

# 🚀 Node.js App - Auto Start no Windows

Este projeto Node.js está configurado para rodar em modo de desenvolvimento usando:

```bash
npm run dev


---

📦 Requisitos

Node.js instalado

npm ou yarn

Windows OS



---

▶️ Como rodar manualmente

npm install
npm run dev


---

⚙️ Rodar automaticamente ao iniciar o Windows

🔹 Método 1: Usando arquivo .bat

1. Crie um arquivo chamado:



start_dev.bat

2. Adicione o seguinte conteúdo:



@echo off
cd C:\caminho\do\teu_projeto
npm run dev

3. Pressione:



Win + R

4. Digite:



shell:startup

5. Coloque o arquivo .bat dentro dessa pasta



✅ Resultado: O projeto inicia automaticamente ao ligar o PC


---

🔹 Método 2: Usando PM2 (Recomendado)

Instalar PM2:

npm install -g pm2

Iniciar o projeto:

pm2 start npm --name "dev-app" -- run dev

Salvar configuração:

pm2 save

Ativar inicialização automática:

pm2 startup

✅ Benefícios:

Reinício automático

Execução em background

Logs e monitoramento



---

⚠️ Importante

npm run dev é para desenvolvimento

Para produção use:


npm run build
npm start


---

📊 Comandos úteis com PM2

pm2 list
pm2 logs
pm2 restart dev-app
pm2 stop dev-app
pm2 delete dev-app


---

🧠 Boas práticas

Use .env para variáveis de ambiente

Configure logs

Evite rodar em modo dev em produção

Monitore o app com PM2



---

📌 Autor

Desenvolvido por [Seu Nome / Syrius Tech]


---

🔐 Licença

Este projeto está sob licença MIT (ou defina conforme necessário).

---

Se quiser, posso:
- 0
- 1
- Ou 2

Só manda 👍
