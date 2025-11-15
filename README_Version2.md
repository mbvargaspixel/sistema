```markdown
# Sistema de Empates — Sportradar / Scraper

Resumo
- Recolhe históricos de jogos (últimos 20 anos) para ligas selecionadas (Portugal, Espanha, Itália, França, Alemanha).
- Calcula taxa de empates por equipa, confronto direto, casa/fora e gera previsões.
- Marca um jogo como "Bom para empatar" quando a probabilidade prevista de empate >= 75%.

Requisitos
- Python 3.10+
- Instalar dependências:
  pip install -r requirements.txt

Configuração
1. Copia `config.example.py` para `config.py`.
2. Se tiveres chave API Sportradar, coloca-a em `config.py` e define as liga(s) a recolher.
3. Se preferires scraping, define `USE_SPORTSRADAR_SCRAPER = True` em `config.py` e adapta SELECTORS no ficheiro `scraper_selenium.py` (se site dinâmico) ou `scraper_requests.py` (estático).

Uso
- Popular DB com dados históricos:
  python main.py --scrape
- Treinar modelo:
  python main.py --train
- Prever um jogo:
  python main.py --predict "Porto" "Benfica" --date 2025-11-08 --method baseline
- Threshold:
  por omissão: 0.75 (75%). Podes alterar com --threshold 0.8

Avisos legais
- Usa a API Sportradar se possível (é a forma correcta).
- Se fizeres scraping, confirma que tens permissão e respeita robots.txt e limits do site.
```