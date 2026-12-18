# campagnaros-eventos

Imagens públicas dos eventos comemorativos da Aurora, servidas em
runtime para o SISAF e o Nexora — atualizar aqui **não** exige
redeploy nem restart de nenhum servidor.

- `manifest.json`: índice `{ events: { <id>: {file, parts, version, sha256, bytes} } }`
- `<id>.png.b64.partN`: PNG em base64 em partes

Para trocar uma imagem: push das partes novas + `version` nova no
manifest. Os sistemas buscam de
`https://raw.githubusercontent.com/wandfernandes/campagnaros-eventos/main/`
com `no-cache` e mostram a nova em ~5 minutos.

Só imagens públicas aqui. Nenhum código, nenhum segredo.
