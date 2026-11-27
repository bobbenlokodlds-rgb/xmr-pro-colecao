# XMR PRO — avisos, testes e versões

Créditos: **Emanuel**. Esta é uma coleção histórica e experimental, não um produto auditado. Os APKs, fontes e vídeos estão na [Release do GitHub](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/tag/colecao-v1). A coleção reúne as 11 versões encontradas: 2.0, 3.0, 3.1, 4.0, 4.1, 4.5, 4.6, 4.7, 5.0, 5.1 e 5.2. Nenhuma delas é declarada “sem bugs”: passar em um teste não prova que não existam falhas.

## Antes de instalar

- Todos os APKs são experimentais e usam **assinatura de teste**; não são um lançamento de produção. Verifique a origem e o arquivo antes de instalar. Android 8/API 26 ou superior; os motores empacotados são `arm64-v8a` e `x86_64`.
- A série 2.0–4.5 usa o pacote `br.com.novax.miner`; a série 4.6–5.2 usa `br.com.novax.xmrnormal`. São aplicativos com identificadores diferentes, não uma atualização direta entre essas séries. Mesmo dentro da mesma série, a atualização pode falhar se uma instalação tiver assinatura diferente. Desinstalar ou limpar dados pode apagar a conta local e outras preferências.
- Mineração consome bateria, RAM e energia, pode aquecer e desgastar o aparelho e **não garante lucro ou H/s**. As leituras de temperatura são da bateria, não necessariamente da CPU. Acompanhe o aparelho; a proteção pode falhar e não controla ventilador. Não use sob calor excessivo.
- Use só um endereço **público** Monero. Nunca informe chave privada, senha bancária ou frase de recuperação. Skins, roleta e bônus da 5.2 não são moedas reais; bônus não garantem velocidade.
- A 5.2 é gratuita, sem cobrança por modos ou VIP. Seu motor XMRig modificado foi compilado para doação automática de 0%; a pool pode cobrar taxas. Em versões antigas pode haver doação do motor (por exemplo, cerca de 1% na 4.6), além de custos de internet, energia, IA e hospedagem.
- Documentos e vídeo da 5.1 falam de preços e pagamentos **históricos**. Eles não valem para a 5.2 gratuita. Não pague nem envie comprovante nesses betas: o servidor de cobrança não está pronto.

## Estado por versão

| Versão | Verificação e limitações conhecidas |
|---|---|
| **2.0** | Interface e parada testadas em Android 8 emulado. Em um teste de trabalho real, o emulador travou sob forte pressão de memória; nenhuma share real foi confirmada. Sem teste em celular físico. |
| **3.0** | Abertura, painel e parada verificados em Android 8 emulado; áudio físico, ARM e share real não foram validados nessa versão. |
| **3.1** | Bolinha e painel exercitados no emulador. A bolinha requer permissão do Android para sobreposição; não há validação em celular físico ARM. |
| **4.0** | IA, áudio e música com testes simulados ou emulados; a chave fictícia não produziu resposta Gemini real. Microfone e áudio físicos não foram comprovados. |
| **4.1** | Ultra Pro e atalhos testados em emulador, com pool inválida. Não comprova hashrate útil, segurança térmica física, IA real ou ARM físico. |
| **4.5** | Uma revisão anterior foi testada em emulador com bateria simulada. O APK atual foi recompilado a partir da fonte, com músicas geradas para a série 5.0; esta recompilação não foi executada no Android. Sem validação física de áudio ou resfriamento. |
| **4.6** | Em teste anterior com pouca memória, o motor foi encerrado com código 137. Uma recompilação anterior abriu em emulador, mas o APK atual, recompilado com músicas da série 5.0, não foi executado no Android. |
| **4.7** | Um problema x86 em teste preliminar foi corrigido e retestado no APK anterior, em emulador com pool fictícia. O APK atual é uma nova recompilação com músicas da série 5.0 e não foi executado no Android. Outros bugs são possíveis. |
| **5.0** | Testes locais, Robolectric e backend emulado. O APK não foi instalado/executado em Android nessa rodada. ADM e modos pagos antigos estão bloqueados; não fazer pagamentos. |
| **5.1** | O APK desta coleção foi recompilado para preservar a versão; sua compilação, assinatura v2 e testes locais de código foram verificados, mas ele não foi executado em Android. Testes de UI da etapa anterior não cobrem todas as últimas alterações. ADM, chat e antigos modos pagos não estão ativos no APK. |
| **5.2** | Cinco testes Robolectric em computador passaram, junto com testes locais e servidor simulado. O APK não foi instalado ou executado em celular físico **nem emulador Android** nesta rodada. Chat e ADM não estão configurados. O motor Linux com mesmo patch passou contra pool fictícia, o que não valida os binários Android ou pool real. |

As fontes recompiladas das versões 4.5, 4.6, 4.7 e 5.1 passaram em testes locais de código no computador; consulte [TESTES-HOST-RECOMPILACOES.txt](TESTES-HOST-RECOMPILACOES.txt). Isso não é execução dos APKs no Android. As recompilações 4.5, 4.6 e 4.7 reutilizam faixas da série 5.0, de modo que não são os mesmos arquivos distribuídos anteriormente; o gerador dessas faixas está no ZIP de fonte 5.0.

A atualização solicitada depois da 5.2 — com nova entrada, jogos, doação Pix voluntária, Ultimate e resfriamento — **ainda não tem APK concluído nesta coleção**. Não confundir o pedido com um recurso já disponível na 5.2.

## Vídeos

- **5.2 — anúncio vertical:** [assistir no Drive](https://drive.google.com/file/d/1lpjP7XLYtSl9ZT92Ny1pRlGIbcAvpvEv/view) • [baixar MP4](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Anuncio-XMR-PRO-5.2-Vertical.mp4) • [legendas estimadas](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Anuncio-XMR-PRO-Legendas.srt) • [prévia](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Previa-Anuncio-XMR-PRO-Vertical.png). Apresenta os recursos gratuitos e sem anúncios no app; a tela 5.2 é simulada. Pix voluntário: confira o destinatário no banco.
- **Todas as versões — história e anúncio:** [assistir no Drive](https://drive.google.com/file/d/10y-hBq3hjr6TpsoYn6-Gb-_3bIe1WpxD/view) • [baixar MP4](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-XMR-PRO-Todas-as-Versoes.mp4) • [legendas, com sincronização estimada](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-XMR-PRO-Legendas.srt) • [roteiro](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Roteiro-XMR-PRO.md). Traz vantagens, desvantagens e agradecimentos com Pix voluntário; confira o destinatário no banco antes de doar.
- **5.2 grátis:** [assistir no Drive](https://drive.google.com/file/d/1JQcp6Zm_t5x1Ole3X9yiNoqdbVRvJL3U/view) • [baixar MP4](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-guia-XMR-PRO-5.2.mp4) • [legendas](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-guia-XMR-PRO-5.2.srt).
- **5.1 histórico:** [assistir no Drive](https://drive.google.com/file/d/1UTMPHvtjIjfE68hRKXWHLdbW4ISJ3Uuy/view) • [baixar MP4](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-guia-XMR-PRO-5.1.mp4) • [legendas](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Video-guia-XMR-PRO-5.1.srt). Referências a preços e pagamentos não se aplicam à 5.2.
- **4.5 histórico:** [assistir no Drive](https://drive.google.com/file/d/1rzbM9GAQJ8-Z1uusZMcacqk0LOPGdul2/view) • [baixar MP4](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/download/colecao-v1/Manual-XMR-PRO-4.5-Beta.mp4).

Os vídeos e algumas imagens são ilustrativos. Ver o vídeo não prova que a versão foi testada em telefone real.

## Códigos-fonte completos e incrementais

Os fontes estão na [Release do GitHub](https://github.com/bobbenlokodlds-rgb/xmr-pro-colecao/releases/tag/colecao-v1). Os pacotes de 2.0, 3.0, 4.6, 4.7, 5.0, 5.1 e 5.2 são projetos-base/completos conforme seus próprios guias. Já **3.1, 4.0, 4.1 e 4.5 são atualizações parciais**:

1. **3.1:** extraia `Codigo-fonte-XMR-PRO-Natal.zip` e depois a atualização `Natal-Bolinha` na mesma pasta.
2. **4.0:** extraia a base Natal e depois a atualização `Natal-IA`; a atualização IA já inclui a bolinha.
3. **4.1:** extraia base Natal, atualização `Natal-IA` e depois atualização `Natal-Ultra-Pro`, sempre na mesma pasta.
4. **4.5:** use a sequência da 4.1 e depois a atualização `4.5-Beta`; também é necessário o vídeo `Manual-XMR-PRO-4.5-Beta.mp4`, disponível na mesma Release, ou configure `GUIDE_VIDEO`.

Leia `ATUALIZACAO-FONTES.md`, `README.md`, `TESTES.md`, as licenças e os requisitos de cada pacote. Chaves privadas de assinatura não estão incluídas; outra chave impedirá atualizar um APK assinado com a chave antiga. O servidor é protótipo, não auditado ou pronto para produção.

## Integridade

Os SHA-256 dos APKs e dos demais arquivos estão em [SHA256-ARQUIVOS-RELEASE.txt](SHA256-ARQUIVOS-RELEASE.txt) e no catálogo. Os hashes dos arquivos enviados foram conferidos com os digests informados pelo GitHub. Uma verificação de nomes e padrões comuns não substitui auditoria de segurança. A chave privada de assinatura não acompanha a coleção.
