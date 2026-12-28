# AXIS Precision Foot Technology · prévia do site

Prévia feita pela RK Performance (https://rkperformance.com.br). Duas páginas, uma para cada público, com a troca no cabeçalho ("Quero a palmilha" | "Sou profissional"):

- `index.html`: quem sente dor e quer a palmilha. Fala da dor, explica a avaliação e leva ao agendamento pelo WhatsApp. Em "Onde você sente dor?", o que a pessoa marca entra na mensagem de agendamento.
- `profissionais/index.html`: profissional de saúde que quer aprender a avaliar. Curso de Podoposturologia, AXIS PRO e contato para a próxima turma.

Cena 3D em `axis3d.js` (three.js pelo jsDelivr) e mídia em `media/`.

- Abertura: vídeo em loop. No computador, `media/hero-16x9.mp4` (1080p) ou `media/hero-16x9-2k.mp4` (1440p, em telas grandes ou de alta densidade); no celular, `media/hero-9x16.mp4` (vertical, com o fade da virada do loop já no arquivo). Os pôsteres `media/hero-poster.jpg` e `media/hero-poster-cel.jpg` são o primeiro quadro de cada um. Se o vídeo não carregar, entra a cena 3D; `?hero=3d` força a cena 3D.
- O painel de leitura da abertura acompanha o tempo do vídeo (`index.html`, função `sync`). Ao trocar o vídeo, ajuste os tempos ali.
- Prévia com `noindex` e `robots.txt` bloqueando buscadores até a aprovação do cliente.
