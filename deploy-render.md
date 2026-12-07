# Como publicar no Render (passo a passo)

O erro `Could not read package.json` acontece quando o Render aponta para uma
pasta errada: ele procurou em `/opt/render/project/src/package.json`, e nessa
pasta não havia nada.

## Opção A — enviando o ZIP (mais rápido)

1. No painel do Render, **New → Web Service**.
2. Escolha **Deploy from a Git repository** ou, se preferir, suba o projeto
   em um repositório (GitHub/GitLab) primeiro.
3. Se for por repositório, confira estes campos:

   | Campo | Valor |
   | --- | --- |
   | Root Directory | *(deixe vazio)* |
   | Build Command | `npm install` |
   | Start Command | `npm start` |
   | Node version | 20 |

   O `package.json` precisa ficar na **raiz** do repositório (não dentro de
   uma subpasta como `rosa-esperanca-sentinela/`). Se o ZIP tiver a pasta
   dentro, o Render não acha o `package.json` — coloque o conteúdo da pasta
   na raiz do repositório, ou preencha **Root Directory** com
   `rosa-esperanca-sentinela`.

## Opção B — Blueprint (usa o render.yaml que veio junto)

1. Suba o projeto em um repositório no GitHub.
2. No Render: **New → Blueprint**, escolha o repositório.
3. O Render lê o `render.yaml` e cria o serviço já configurado.

## Depois do deploy

- O endereço fica tipo `https://rosa-esperanca.onrender.com`.
- O servidor já usa a porta do Render (`process.env.PORT`), não precisa mexer.
- **Atenção:** o plano free do Render não mantém o disco. O `db.json` volta ao
  estado do deploy a cada reinício — para guardar os dados de verdade, use um
  disco persistente (pago) ou um banco.
