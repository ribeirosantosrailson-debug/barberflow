# BarberFlow — Pronto para Vercel

Este pacote já contém o **BarberFlow** pronto para publicar na Vercel em menos de 3 minutos (zero configuração de build).

## Como publicar na Vercel (jeito mais rápido)

1. Descompacte este arquivo `.zip` em uma pasta no seu computador.
2. Crie um repositório no GitHub (pode ser privado) e envie os arquivos (`index.html`, `vercel.json` e `README.md`).
3. Acesse [vercel.com](https://vercel.com), clique em **Add New → Project**, escolha o repositório e clique em **Deploy**.
4. Pronto! A Vercel gera um link `https://seu-projeto.vercel.app` ativo na hora.

### Ou via terminal (Vercel CLI)
```bash
npx vercel --prod
```

## Próximos passos para multi-dispositivo e WhatsApp 100% real
- **Hoje (no ar imediatamente):** todo o fluxo visual, ingresso PNG, QR Code, painéis e automação simulada funcionam direto no navegador (dados salvos localmente em cada aparelho).
- **Para sincronizar celulares diferentes em tempo real:** conectar ao **Supabase** ou **Firebase** (banco de dados online).
- **Para enviar o lembrete automático com o celular fechado:** criar uma tarefa agendada no servidor (Cron / Edge Function) integrada a uma API de WhatsApp (Meta oficial, Evolution ou Z-API).
