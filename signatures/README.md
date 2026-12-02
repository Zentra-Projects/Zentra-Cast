# Zentra Projects — assinatura de snapshot

O arquivo `ZENTRA-SOURCE.asc` é um atestado OpenPGP do commit e da árvore indicados nele. Não é assinatura do objeto commit Git nem certificação automática do GitHub.

Fingerprint esperado: `88A750D3B4421743A91169C4921CE9888370E760`.

Confirme o fingerprint por um canal confiável antes de confiar na chave. Para verificar: `gpg --import signatures/ZENTRA-PUBLIC-KEY.asc` e `gpg --verify signatures/ZENTRA-SOURCE.asc`. Compare o commit e a árvore assinados com os objetos Git correspondentes.

A branch de produção não foi alterada. Novos snapshots precisam de novas assinaturas.
