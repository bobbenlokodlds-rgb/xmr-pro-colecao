# Como atualizar a coleção no GitHub

A coleção foi organizada no repositório público [xmr-pro-colecao](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao), na conta autorizada pelo responsável. A página usa o GitHub Pages e os arquivos maiores ficam na [Release da coleção](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/tag/colecao-v1).

## Editar a página ou os slides

1. Abra o repositório. Para alterar o texto da página, abra `index.html` e clique no ícone de lápis; finalize em **Commit changes**. A atualização do Pages pode levar alguns minutos.
2. Para substituir os slides, baixe o PowerPoint, edite-o e use **Add file → Upload files** na raiz do repositório, mantendo o mesmo nome. Também atualize o PDF se quiser que os dois continuem iguais.
3. Abra **Settings → Pages** e confira o endereço e o estado da publicação. O endereço do repositório é diferente do endereço da página.
4. Abra a página em janela anônima e teste os botões e os arquivos depois de qualquer mudança.

## Acrescentar um novo APK

1. Só publique o APK depois de terminá-lo, assiná-lo, testar o que for possível e documentar as limitações. Nunca publique senhas ou chaves privadas.
2. Abra a Release, escolha **Edit** e anexe o APK e seus códigos-fonte/licenças correspondentes. Registre versão, hash e testes. Após salvar, copie o link real do arquivo.
3. Atualize `index.html`, os slides e `catalogo.json` com o link real, o tamanho, o SHA-256 e os avisos. Não diga “sem bugs” apenas porque passou um teste.
4. Para atualizar a lista de integridade, calcule `sha256sum NOME-DO-ARQUIVO` em um computador e acrescente o resultado em `SHA256-ARQUIVOS-RELEASE.txt`.

A atualização solicitada após a 5.2 não estava concluída na montagem desta coleção; não a apresente como APK pronto. Os vídeos também têm cópias para visualização no Drive. O Google Drive bloqueou alguns APKs e fontes para acesso público; os botões principais usam os arquivos da Release no GitHub.
