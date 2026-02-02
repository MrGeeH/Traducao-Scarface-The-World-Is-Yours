Scarface: The World is Yours - (PT-BR)
Este repositório contém a tradução do jogo Scarface: The World is Yours para Português Brasileiro.

🚀 Diferenciais Técnicos
Diferente de traduções manuais ou simples ferramentas de substituição, este projeto utiliza uma esteira de automação robusta:

IA-Driven Localization: Integração com o modelo Gemini 1.5 Flash via API para tradução contextual, utilizando gírias pesadas e adaptação cultural fiel.

Byte-Matching & Integrity: Algoritmos em Python que garantem que os arquivos traduzidos não excedam o tamanho original em bytes, prevenindo corrupção nos contêineres .rcf.

Power of Two Validation: Preservação da integridade estrutural para evitar crashes de textura comuns na engine Pure3D.

🛠️ Arquitetura do Projeto
O fluxo de trabalho foi desenhado para processar 228 pastas de dados de forma recursiva:

Extração: Utilização do QuickBMS com scripts .bms específicos para descompactar os arquivos .rcf.

Processamento: O script Python localiza arquivos .p3d em pastas críticas como art/subtitles e textbible.

Tradução: O executável Scarface_P3D_Text_Tool extrai o texto, que é processado pela IA e reinjetado mantendo o alinhamento binário.

Reimportação: Injeção dos arquivos traduzidos de volta aos contêineres originais sem comprometer outros ativos (sons/texturas).

📋 Pré-requisitos para usar a tradução
Deve remover o arquivo cement.rcf do diretorio do jogo - OBS: REMOVA ELE DA PASTA MOVENDO OU GUARDANDO COMO BACKUP EM OUTRO LUGAR.

Após removido o cement.rcf da pasta do jogo você cola todos os arquivos e pasta baixado nesse projeto.


🤝 Créditos
MrGeH: Tradução, scripts de automação e integração de IA.
