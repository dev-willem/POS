# Como rodar o projeto (Windows)

Passo a passo para subir a API e a interface web na sua máquina.

## 1. Instale o Python

1. Baixe o Python 3.10 ou mais recente em <https://www.python.org/downloads/>.
2. No instalador, **marque "Add python.exe to PATH"** antes de clicar em *Install Now*.
3. Abra um terminal novo (PowerShell ou Prompt de Comando) e confira:

   ```powershell
   python --version
   ```

   Se aparecer `Python 3.x.x`, está pronto. Se abrir a Microsoft Store ou der "não reconhecido", reinstale marcando a opção do PATH (ou use `py` no lugar de `python` nos comandos abaixo).

## 2. Baixe o projeto

Com Git:

```powershell
git clone <url-do-repositorio>
cd <pasta-do-repositorio>
```

Sem Git: no GitHub, clique em **Code > Download ZIP**, extraia e abra o terminal dentro da pasta extraída.

## 3. Entre na pasta do projeto

```powershell
cd pos-projeto-final
```

## 4. Crie e ative o ambiente virtual

```powershell
python -m venv venv
venv\Scripts\activate
```

O terminal passa a mostrar `(venv)` no início da linha.

> **Erro "a execução de scripts foi desabilitada neste sistema" no PowerShell?** Rode uma vez:
>
> ```powershell
> Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
> ```
>
> e tente ativar de novo. Alternativa: use o Prompt de Comando (`cmd`), onde o mesmo comando funciona sem isso.

## 5. Instale as dependências

```powershell
pip install -r requirements.txt
```

## 6. Rode o sistema

```powershell
python app.py
```

Quando aparecer `Running on http://127.0.0.1:5000`, abra no navegador:

**<http://127.0.0.1:5000>**

O banco `banco.db` é criado automaticamente na primeira execução. Para parar o servidor, pressione `Ctrl + C` no terminal.

> Não abra os arquivos `.html` com duplo clique: a interface usa módulos JavaScript, que só funcionam servidos pelo Flask.

## 7. Escolha o backend da interface

A interface funciona com dois backends. A escolha fica salva no navegador; para trocar, abra a página com o parâmetro `?api=`:

| Backend | Como usar | Onde ficam os dados |
| --- | --- | --- |
| **Flask + SQLite** | abra <http://127.0.0.1:5000/?api=flask> (basta o `python app.py` do passo 6) | `banco.db` |
| **JSON Server** (padrão) | abra <http://127.0.0.1:5000/?api=json> e suba a API em outro terminal: `npm install` (1ª vez) e `npm run api` (exige Node.js 22.12+) | `db.json` |

Os dois bancos são independentes: o que é cadastrado em um não aparece no outro.

## 8. Teste rápido na interface

1. **Corridas** → cadastre uma corrida.
2. **Professores** → cadastre um professor.
3. **Checkpoints** → cadastre um checkpoint escolhendo a corrida e o professor.
4. Recarregue a página (`F5`): os dados continuam lá.
5. Tente excluir a corrida ou o professor que tem checkpoint: aparece uma mensagem de bloqueio.
6. Tente cadastrar dois checkpoints com o mesmo número na mesma corrida: também é bloqueado.

## 9. Teste rápido na API Flask (opcional)

Com o servidor rodando, abra **outro** terminal e execute (PowerShell):

```powershell
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/professores -ContentType "application/json" -Body '{"nome":"Prof. Ana"}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/corridas -ContentType "application/json" -Body '{"nome":"Trilha da Serra"}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/corridas/1/checkpoints -ContentType "application/json" -Body '{"numero":1,"id_professor":1}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/equipes -ContentType "application/json" -Body '{"nome":"Equipe Aventura"}'
Invoke-RestMethod -Method Post -Uri http://127.0.0.1:5000/passagens -ContentType "application/json" -Body '{"id_corrida":1,"id_checkpoint":1,"id_equipe":1}'
Invoke-RestMethod http://127.0.0.1:5000/corridas/1
Invoke-RestMethod http://127.0.0.1:5000/equipes/1/historico
```

Rotas `GET` também podem ser abertas direto no navegador, ex.: <http://127.0.0.1:5000/corridas>. A lista completa de endpoints está no [README](README.md#endpoints). A interface usa as rotas `/api/...` (ex.: <http://127.0.0.1:5000/api/corridas>), no mesmo formato do JSON Server.

## Próximas vezes

Só é preciso repetir os passos 3, 4 (apenas a linha `venv\Scripts\activate`) e 6 (e `npm run api` se usar o JSON Server).

## Problemas comuns

| Problema | Solução |
| --- | --- |
| `python` não é reconhecido | Reinstale o Python marcando "Add python.exe to PATH", ou use `py` |
| Erro de execução de scripts ao ativar o venv | Veja a nota do passo 4 |
| `ModuleNotFoundError: No module named 'flask'` | O venv não está ativo (falta o `(venv)`); ative e rode o `pip install` de novo |
| Porta 5000 em uso | Feche o outro programa que usa a porta, ou o terminal antigo onde o servidor ainda roda |
| Quero zerar os dados | Flask: pare o servidor e apague `banco.db`. JSON Server: `git checkout db.json` |
