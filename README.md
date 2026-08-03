# Privacy Policies — GitHub Pages

Site estático para hospedar políticas de privacidade de múltiplos apps móveis (AdMob / GDPR).

## Estrutura

```
policies-privacy/
├── index.html                        # Lista todos os apps
├── css/style.css                     # Estilos compartilhados
├── apps/
│   ├── monitix-stock-alerts/
│   │   └── index.html                # Política do Monitix Stock Alerts
│   └── clock-alarm-timer-stopwatch/
│       └── index.html                # Política do Clock Alarm Timer Stopwatch
└── .nojekyll
```

Cada app tem sua própria URL:

| App | URL |
|-----|-----|
| Monitix Stock Alerts | `/apps/monitix-stock-alerts/` |
| Clock Alarm Timer Stopwatch | `/apps/clock-alarm-timer-stopwatch/` |

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (ex: `polices-lp`)
2. Envie este projeto:
   ```bash
   git init
   git add .
   git commit -m "Add privacy policies site"
   git remote add origin https://github.com/SEU_USUARIO/polices-lp.git
   git push -u origin main
   ```
3. No GitHub: **Settings → Pages → Source → Deploy from branch → `main` / `/ (root)`**
4. Aguarde alguns minutos. O site ficará em:
   `https://SEU_USUARIO.github.io/polices-lp/`

## URL para o AdMob

Use esta URL no painel AdMob (GDPR → Privacy Policy URL):

```
https://SEU_USUARIO.github.io/polices-lp/apps/monitix-stock-alerts/
```

## Adicionar um novo app

1. Copie a pasta de um app existente:
   ```bash
   cp -r apps/monitix-stock-alerts apps/nome-do-novo-app
   ```
2. Edite `apps/nome-do-novo-app/index.html` com os dados do novo app
3. Adicione um card em `index.html` na lista de apps
4. Faça commit e push — o GitHub Pages atualiza automaticamente

## Personalizar

- **E-mail de contato:** altere `privacy@siegeappp.com` na política do Monitix
- **Data de atualização:** atualize o campo "Last updated" ao modificar a política
# policies-privacy
# policies-privacy
