# comm-lawyers

Empacotamento BigCommunity do [**Big Advogados**](https://github.com/xathay/big-advogados) — stack jurídica completa para advogados brasileiros no GNU/Linux.

## O que é

Aplicativo GTK4/Adwaita que simplifica o uso de certificados digitais ICP-Brasil (A1 e A3), assinatura digital de PDFs, integração com sistemas judiciais (PJe, e-SAJ, PROJUDI, eProc), WebSigner nativo e gerenciamento de drivers de token USB.

## Funcionalidades principais

- Detecção automática de tokens USB A3 (40+ modelos catalogados) via udev hotplug
- Carregamento de certificados A1 (PFX/P12)
- Assinador digital de PDFs com carimbo visual ICP-Brasil
- WebSigner — substituto livre do binário proprietário do Web Signer (Softplan/Lacuna)
- Acesso direto a 39 sistemas judiciais organizados por tribunal
- 68 drivers de token catalogados com instalação assistida via AUR
- Integração automática com Firefox, Chrome, Chromium, Brave, Edge e Opera (NSS/PKCS#11)
- PJeOffice Pro com correção automática de escala HiDPI

## Estrutura

```
pkgbuild/
├── PKGBUILD             # Receita do pacote (CI BigCommunity)
└── pkgbuild.install     # Hooks pós-instalação (udev, pcscd, ícones)
```

A receita puxa o código diretamente de [xathay/big-advogados](https://github.com/xathay/big-advogados) (branch `main`) e produz o pacote `comm-lawyers`, que entrega o binário `big-certificados` em `/usr/bin/`.

## Upstream

- Repositório do código-fonte: <https://github.com/xathay/big-advogados>
- Mantenedor upstream: Leonardo Athayde \<leoathayde@gmail.com\>
- Licença: MIT

## Compatibilidade

- BigLinux
- BigCommunity
- Qualquer distribuição baseada em Arch Linux (Manjaro, EndeavourOS, CachyOS)
