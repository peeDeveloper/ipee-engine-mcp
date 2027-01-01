# iPee Engine 2 — servidor MCP

Crie jogos 2D e 3D conversando com um assistente compatível com [MCP](https://modelcontextprotocol.io) (Claude, ChatGPT, Gemini, Grok, Cursor, VS Code e outros). O assistente monta a cena, escreve os scripts e exporta o jogo. O projeto abre no aplicativo iPee Engine 2.

> "Crie um RPG chamado Reino Perdido, coloque um dragão perto da vila e uma missão de juntar 10 moedas, e exporte o APK."
>
> "Modele um robô com braços que mexem, faça a animação de acenar e coloque ele na entrada."
>
> "Deixe o jogo online para 4 pessoas, teste a conexão e exporte para Windows."

## Instalar no computador

Requer [Node.js 22+](https://nodejs.org) e [Git](https://git-scm.com). Não precisa de chave nem de conta. O primeiro uso baixa cerca de 300 MB, porque a biblioteca de modelos vem junto.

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

## Usar em qualquer IA, com os seus projetos

1. No aplicativo iPee Engine 2 (3.0 ou mais novo; na 2.2 funciona sem os testes dentro do aplicativo): **Configurações › Conexão externa (MCP)**, ligue **Permitir acesso externo** e toque em **Copiar**.
2. Na sua IA, adicione um conector com esse endereço. Ele tem esta forma: `https://ipee-engine-mcp.onrender.com/c/SUA-CHAVE/mcp`
3. Peça pelo nome: "abra o projeto M e coloque três inimigos". Sem nome, vale o projeto aberto no aplicativo.

O que a IA muda aparece no aplicativo sozinho, e o que você muda no aplicativo chega à IA. Antes de receber mudanças, o aplicativo guarda um backup.

O endereço é secreto: quem o tiver pode ver e editar seus projetos. Em **Trocar** você cria outro e o antigo para de funcionar. Ligada, a conexão envia uma cópia dos projetos ao servidor; a chave de assinatura dos APKs e a página de apoio ficam de fora.

O endereço `https://ipee-engine-mcp.onrender.com/mcp`, sem chave, também funciona, mas só para projetos novos criados por ele e exportados em ZIP.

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

**IA sem suporte a MCP:** as mesmas ferramentas existem como API comum, descrita em `openapi.json` no lugar de `mcp` no fim do endereço. Serve para GPTs personalizados (Actions), n8n e agentes próprios: `POST /api/<ferramenta>` com os parâmetros em JSON. Uma IA que só conversa, sem conectores nem ações, não consegue usar o engine.

**Pelas APIs** (OpenAI, Gemini, xAI, Anthropic): informe o mesmo endereço como servidor MCP remoto.

Se o assistente se perder, peça: "comece por consultar com assunto guia".

## Hospedar o seu

[Publique no Render](https://render.com/deploy?repo=https://github.com/peeDeveloper/ipee-engine-mcp) (há plano gratuito) ou em qualquer hospedagem com Node.js, usando `npm start`, e informe `https://SEU-ENDERECO` em **Servidor**, na mesma tela do aplicativo.

No plano gratuito do Render, o servidor dorme após cerca de 15 minutos sem uso, demora cerca de 1 minuto para acordar e perde as cópias. O aplicativo reenvia tudo quando é aberto, mas mudanças da IA que ele ainda não recebeu se perdem: abra o aplicativo logo depois de editar. Conexões sem uso são apagadas em 7 dias; projetos criados sem chave, em 24 horas. Variáveis: `PORT`, `PUBLIC_URL` (endereço público, se não for detectado) e `IPEE_DIR`.

## Ferramentas

| Ferramenta | O que faz |
| --- | --- |
| `consultar` | Guia de uso, modelos de jogo, objetos prontos, componentes e API de scripts |
| `buscar_recursos` | Procura na biblioteca do engine e nos mais de 900 modelos CC0 da Loja |
| `criar_projeto` | Cria um jogo a partir de um dos 13 modelos |
| `listar_projetos`, `gerenciar_projeto` | Lista, duplica e exclui projetos |
| `importar_projeto` | Abre um ZIP (só no modo local) |
| `ver_projeto`, `ver_cena`, `ler_arquivo` | Consulta o que já existe |
| `adicionar_objetos`, `alterar_objetos`, `remover_objetos` | Monta a cena |
| `organizar_objetos` | Duplica, agrupa e leva objetos para outra cena |
| `editar_cena`, `gerenciar_cena` | Céu, neblina, gravidade, cenas novas, cópia e exclusão |
| `esculpir_terreno`, `pintar_tiles` | Molda o terreno 3D e pinta mapas 2D |
| `criar_material` | Cor, textura, metal, brilho e transparência |
| `escrever_script` | Lógica do jogo em JavaScript, com API em português |
| `adicionar_recursos` | Copia sons, texturas, modelos e mapas para o projeto |
| `enviar_arquivo`, `gerenciar_arquivo` | Traz imagens, sons e modelos `.glb` de fora; renomeia, duplica, exclui e limpa |
| `modelar` | Cria e edita modelos 3D: formas, extrusão, chanfro, espelho, furos, materiais, esqueleto |
| `ver_modelo` | Mostra o modelo em três ângulos, com medidas e triângulos |
| `criar_pessoa` | Pessoa realista com rosto, corpo, cabelo, roupas e esqueleto |
| `animar` | Cria animações por poses, usa prontas, muda velocidade e repetição |
| `criar_interface` | Menus, HUDs, botões e painéis que já funcionam |
| `multiplayer` | Liga o modo online, prepara a cena, testa o servidor e roda a prova com 2 jogadores no aplicativo |
| `configurar_projeto` | Nome, objetivo, itens, conquistas, multiplayer, teclas e dados do APK e do computador |
| `verificar_projeto` | Procura recursos ausentes, scripts inválidos e referências quebradas, e corrige o que for seguro |
| `exportar` | ZIP do projeto, site, APK assinado, AAB, Windows (EXE) ou Linux |
| `controlar_app` | No aplicativo aberto: abre projeto e cena, roda o jogo, mede o desempenho, lê o console, captura a tela, desfaz |
| `configurar_app`, `backups` | Configurações do aplicativo e backups do aparelho |

`controlar_app`, `configurar_app` e `backups` só existem no endereço com chave e agem no aplicativo aberto na tela. Sem a conexão, exporte em ZIP e abra em **Meus Projetos › Importar**.

`servidor.mjs` é gerado a partir do código do iPee Engine 2.

## Licença

Código sob a [licença MIT](LICENSE). Sons, texturas e parte dos modelos são CC0; outros modelos são CC BY e pedem crédito ao autor, que os jogos exportados mostram em Pausa › Créditos; as bibliotecas de terceiros mantêm as próprias licenças. Autores em [CREDITOS.md](CREDITOS.md).
