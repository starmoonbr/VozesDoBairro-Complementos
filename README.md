# Vozes do Bairro — Complementos

Distribuição oficial dos arquivos complementares do mod Vozes do Bairro para The Sims 4, no Windows x64.

## Download

[Baixar os complementos no GitHub Releases](https://github.com/starmoonbr/VozesDoBairro-Complementos/releases/latest)

Escolha o arquivo `VozesDoBairro-Complementos-<versão>.zip` correspondente à versão do mod instalada.

## Conteúdo do ZIP

- **ConectorIABairro.exe** — síntese de voz neural e conexão HTTPS com provedores de IA online.
- **VozesGPU.vdb** — aceleração de voz em GPU via CUDA e DirectML. O processamento por CPU e a IA online podem funcionar sem este arquivo.
- **PainelBairro.exe** — painel externo opcional.
- **LICENCAS_MOTOR.md** — informações e licenças dos componentes utilizados.

## Instalação

1. Instale o mod Vozes do Bairro para The Sims 4.
2. Extraia o ZIP dos complementos.
3. Copie `ConectorIABairro.exe` e, se desejar aceleração por GPU, `VozesGPU.vdb` para a mesma pasta em que está `VozesDoBairro.ts4script`. Geralmente é `Documentos/Electronic Arts/The Sims 4/Mods/VozesDoBairro`.
4. Abra o jogo. Nas configurações do mod, ative as vozes neurais se desejar usá-las.
5. Se quiser utilizar o painel externo, execute `PainelBairro.exe` manualmente.

Para atualizar, feche o jogo antes de substituir os arquivos e preserve a pasta `DadosVozes`.

## Processamento de voz

O conector oferece processamento por CPU e aceleração para GPUs compatíveis via CUDA (NVIDIA) ou DirectML (NVIDIA, AMD e Intel). A disponibilidade de cada modo depende do hardware e dos drivers instalados.

O uso dos provedores de IA online é opcional. Configure suas próprias credenciais no mod. A síntese de voz neural é realizada localmente no computador.

## Licenças

Consulte `LICENCAS_MOTOR.md`, incluído no ZIP, para informações sobre os componentes e respectivos termos.
