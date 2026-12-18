# campagnaros-eventos

Imagens e vídeos públicos dos eventos comemorativos da Aurora, servidas em
runtime para o SISAF e o Nexora — atualizar aqui **não** exige
redeploy nem restart de nenhum servidor.

- `manifest.json`: índice `{ events: { <id>: {file, parts, version, sha256, bytes} } }`
- `<id>.png.b64.partN`: PNG em base64 em partes

Para trocar uma imagem: push das partes novas + `version` nova no
manifest. Os sistemas buscam de
`https://raw.githubusercontent.com/wandfernandes/campagnaros-eventos/main/`
com `no-cache` e mostram a nova em ~5 minutos.

Só mídia pública aqui. Nenhum código, nenhum segredo.

## Vídeos do avatar por data comemorativa (sem redeploy)

`manifest.json` também tem `avatarLooks`: `{ <id>: {version, window:{from,to}
(MM-DD, America/Sao_Paulo), states:{idle|waking|working|making|milestone:
{file,parts}}, dark:{...}} }` e os arquivos `avatar-<id>-<estado>.mp4.b64`
(+ `avatar-<id>-dark-<estado>.mp4.b64`).

Nexora e SISAF buscam o manifest em runtime: na janela do evento a Aurora
usa esses vídeos (Natal 18–25/12, Ano Novo 26/12–01/01); fora da janela,
volta ao look do clima. Para trocar/gerar vídeo novo de uma data: push dos
`.b64` aqui + `version` nova no manifest — sem redeploy, sem restart.
Cópia local de reserva também fica nos dois sistemas.
