# TonesZ — Protótipo funcional

## Como executar
1. Extraia o ZIP.
2. Abra a pasta `TonesZ`.
3. Inicie um servidor local na pasta:
   - Windows: abra PowerShell nessa pasta e execute `python -m http.server 8000`
   - Se preferir, use a extensão Live Server do VS Code.
4. Acesse `http://localhost:8000`.

O microfone exige permissão do navegador e contexto seguro (localhost ou HTTPS).

## Recursos incluídos
- Importação de áudio pelo seletor ou arrastar e soltar.
- Gravação pelo microfone.
- Limites de duração: 30 segundos a 10 minutos.
- Reprodução do áudio.
- Análise espectral no navegador (Web Audio API).
- Estimativa de tonalidade maior/menor.
- Estimativa de tríades/acordes ao longo do áudio.
- Campo harmônico diatônico de sete graus.
- Classes de notas detectadas.
- Linha do tempo e relatório TXT.

## Limitações técnicas desta versão
Este é um protótipo de análise DSP executado no navegador. A análise espectral por si só não separa perfeitamente instrumentos nem distingue sempre fundamentais de harmônicos. A sequência de acordes e a tonalidade são estimativas, não transcrição garantida. Para uma versão de produção com maior precisão, será necessário integrar modelos especializados de transcrição polifônica (por exemplo, modelos de áudio/MIDI), estimativa de tonalidade com modulações, separação de fontes e validação musical.
