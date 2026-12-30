# iPee Engine 2 — servidor MCP

Crie jogos 2D e 3D conversando com um assistente compatível com [MCP](https://modelcontextprotocol.io) (Claude, ChatGPT, Gemini, Grok, Cursor, VS Code e outros). O assistente monta a cena, escreve os scripts e exporta o jogo. O projeto abre no aplicativo iPee Engine 2.

> "Crie um RPG chamado Reino Perdido, coloque um dragão perto da vila e uma missão de juntar 10 moedas, e exporte o APK."

## Instalar no computador

Requer [Node.js 20+](https://nodejs.org) e [Git](https://git-scm.com). Não precisa de chave nem de conta.

**Claude Desktop, Cursor e similares** — no arquivo de configuração MCP:

```json
{
  "mcpServers": {
    "ipee-engine": {
      "command": "npx",
      "args": ["-y", "github:peeDeveloper/ipee-engine-mcp"]
    }
  }
}
```

**Claude Code**

```sh
claude mcp add ipee-engine -- npx -y github:peeDeveloper/ipee-engine-mcp
```

**VS Code**

```sh
code --add-mcp '{"name":"ipee-engine","command":"npx","args":["-y","github:peeDeveloper/ipee-engine-mcp"]}'
```

Os projetos ficam em `iPee-Engine`, na sua pasta de usuário. Para mudar, defina `IPEE_DIR`.

**Gemini CLI**

```sh
gemini mcp add --transport http ipee-engine https://ipee-engine-mcp.onrender.com/mcp
```

## Usar em qualquer IA, pelo site ou celular

Endereço do servidor público:

```
https://ipee-engine-mcp.onrender.com/mcp
```

Não há login: quando perguntarem a autenticação, escolha **nenhuma** e deixe OAuth vazio. Os nomes dos menus e os planos que liberam conectores próprios mudam com frequência; se a opção não aparecer, veja a ajuda da sua IA.

| IA | Onde adicionar |
| --- | --- |
| Claude | Configurações › Conectores › Adicionar conector personalizado |
| ChatGPT | No site: Plugins › adicionar servidor MCP próprio, autenticação "No authentication". A OpenAI garante o recurso nos planos Business, Enterprise e Edu; nos individuais, depende da conta |
| Gemini | No site: Configurações › Apps conectados › Adicionar app personalizado; depois funciona também no celular. O Google exige 18 anos ou mais, histórico ligado e, por enquanto, estar nos EUA |
| Grok | [grok.com/connectors](https://grok.com/connectors) › New Connector › Custom |
| Mistral (Le Chat) | Connectors › Add › Custom MCP Connector |
| Perplexity | Configurações › Connectors › Custom connector › Remote |
| Meta Muse | Peça na conversa: "conecte este servidor MCP" e cole o endereço |
| Cursor, VS Code, Gemini CLI e outros | Configuração MCP, com o endereço acima (transporte HTTP) |

**IA sem suporte a MCP:** as mesmas ferramentas existem como API comum, descrita em `https://ipee-engine-mcp.onrender.com/openapi.json`. Serve para GPTs personalizados (Actions), n8n e agentes próprios: `POST /api/<ferramenta>` com os parâmetros em JSON. Uma IA que só conversa, sem conectores nem ações, não consegue usar o engine.

**Pelas APIs** (OpenAI, Gemini, xAI, Anthropic): informe o mesmo endereço como servidor MCP remoto.

Se o assistente se perder, peça: "comece por consultar com assunto guia".

## Hospedar o seu

[Publique no Render](https://render.com/deploy?repo=https://github.com/peeDeveloper/ipee-engine-mcp) (há plano gratuito) ou em qualquer hospedagem com Node.js, usando `npm start`, e use `https://SEU-ENDERECO/mcp`.

No modo pela internet cada projeto só é acessado pelo id secreto dele. Projetos parados por 24 horas, ou os mais antigos quando há mais de 150, são apagados; exporte o ZIP para guardar. No plano gratuito do Render, o servidor dorme sem uso, demora cerca de 1 minuto para acordar e perde os projetos ao reiniciar. Variáveis: `PORT`, `PUBLIC_URL` (endereço público, se não for detectado) e `IPEE_DIR`.

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| `consultar` | Guia de uso, modelos de jogo, objetos prontos, componentes e API de scripts |
| `buscar_recursos` | Procura na biblioteca do engine e nos mais de 900 modelos CC0 da Loja |
| `criar_projeto` | Cria um jogo a partir de um dos 10 modelos |
| `listar_projetos`, `importar_projeto` | Projetos do computador (só no modo local) |
| `ver_projeto`, `ver_cena`, `ler_arquivo` | Consulta o que já existe |
| `adicionar_objetos`, `alterar_objetos`, `remover_objetos` | Monta a cena |
| `editar_cena` | Céu, neblina, gravidade, cenas novas e cena inicial |
| `escrever_script` | Lógica do jogo em JavaScript, com API em português |
| `adicionar_recursos` | Copia sons, texturas, modelos e mapas para o projeto |
| `configurar_projeto` | Nome, objetivo, itens, conquistas, multiplayer e dados do APK |
| `verificar_projeto` | Procura recursos ausentes, scripts inválidos e referências quebradas |
| `exportar` | ZIP do projeto, site do jogo ou APK assinado |

Para continuar no aplicativo, exporte em ZIP e abra em **Meus Projetos › Importar**.

`servidor.mjs` é gerado a partir do código do iPee Engine 2.

## Licença

Código sob a [licença MIT](LICENSE). Modelos, sons e texturas são CC0; as bibliotecas de terceiros mantêm as próprias licenças. Autores em [CREDITOS.md](CREDITOS.md).
