# Re Cruz To Go · Dashboard de Mídia Paga

Painel público (GitHub Pages) da campanha de Natal da Re Cruz To Go, feito pelo Studio Blooma.

Os dados ficam em `data/`, nos mesmos 5 CSVs do dashboard no Claude: `meta_diario.csv`, `meta_conjuntos.csv`, `meta_campanha.csv`, `loja_eventos.csv` e `nuvemshop_catalogo.csv`. Uma rotina automática lê o Gerenciador de Anúncios, o Gerenciador de Eventos e a Nuvemshop a cada 2 horas e envia os CSVs para cá num commit "Atualização automática". A página lê os CSVs a cada acesso e a cada 10 minutos, sem nenhuma chave no código.
