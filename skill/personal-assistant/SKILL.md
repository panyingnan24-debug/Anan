---
name: personal-assistant
description: Personal daily briefing and productivity assistant. Generates morning briefings with priorities, habits, and self-care reminders. Use when starting your day, planning tasks, or maintaining daily routines and personal development. A minimalist personal productivity skill focused on you.
---

# Personal Assistant

## Overview / VisÃ£o Geral

Generate personalized daily briefings with morning motivation, priorities, habit tracking, and evening reflection. Focus on productivity and well-being with minimal complexity.

Gerencie briefings diÃ¡rios personalizados com motivaÃ§Ã£o matinal, prioridades, hÃ¡bitos e reflexÃ£o noturna. Foque em produtividade e bem-estar com complexidade mÃ­nima.

## Quick Start / InÃ­cio RÃ¡pido

```bash
# Generate daily briefing
python3 scripts/daily_briefing.py --location Columbus --summary

# Save to file
python3 scripts/daily_briefing.py --output daily_briefing.json
```

## Workflow / Fluxo de Trabalho

### Morning Routine / Rotina Matinal

Start your day with a structured briefing:

1. **Motivation:** Positive start with intention / MotivaÃ§Ã£o: comeÃ§o positivo com intenÃ§Ã£o
2. **Weather:** Check conditions for the day / Clima: verifique condiÃ§Ãµes do dia
3. **Priorities:** Set top 3 tasks / Prioridades: defina top 3 tarefas
4. **Habits:** Track daily goals / HÃ¡bitos: acompanhe metas diÃ¡rias

### During the Day / Durante o Dia

Use briefing as your reference:
- Check priorities list / Verifique lista de prioridades
- Mark completed habits / Marque hÃ¡bitos completados
- Take breaks and stay hydrated / FaÃ§a pausas e mantenha-se hidratado

### Evening Review / RevisÃ£o Noturna

End your day with reflection:
- What did I accomplish? / O que eu conquistei?
- What am I grateful for? / Pelo que eu sou grato?
- What could I improve? / O que eu poderia melhorar?
- Set tomorrow's priority / Defina prioridade de amanhÃ£

## Usage / Uso

### Generate Briefing / Gerar Briefing

```bash
python3 scripts/daily_briefing.py --location Columbus --summary
```

Output:

```
ð Daily Briefing - 2026-02-11 (Wednesday)

ð Good Morning!
Start your day with focus and intention.

ð¡ Weather Check
Check the weather in Columbus before heading out.

ð¯ Today's Focus
Top 3 priorities:
1. _____________________________
2. _____________________________
3. _____________________________

â Daily Habits
â Morning routine
â Hydration goals
â Learning time
â Evening review

ð Self-Care
Remember to take breaks and stay hydrated.

ð Evening Review
1. What did I accomplish today?
2. What am I grateful for?
3. What could I have done better?
4. Tomorrow's top priority?
```

### Parameters / ParÃ¢metros

| Parameter | Description | DescriÃ§Ã£o | Default |
|-----------|-------------|-------------|----------|
| `--location` | Your city / Sua cidade | Columbus | `--location Miami` |
| `--output` | Output file / Arquivo de saÃ­da | daily_briefing.json | `--output briefing.json` |
| `--summary` | Print readable output / Imprimir saÃ­da legÃ­vel | false | `--summary` |

## Daily Automation / AutomaÃ§Ã£o DiÃ¡ria

Set up morning briefings with OpenClaw cron:

```bash
# Every day at 7 AM
openclaw cron add \
  --schedule "0 7 * * *" \
  --tz "America/New_York" \
  --message "Generate my daily briefing"
```

Or manually:

```bash
# Morning (7 AM)
python3 scripts/daily_briefing.py --location Columbus --summary

# Evening (9 PM)
python3 scripts/daily_briefing.py --location Columbus --summary
```

## Output Format / Formato de SaÃ­da

### JSON Structure

```json
{
  "generated_at": "2026-02-11T07:00:00.000Z",
  "location": "Columbus",
  "date": "2026-02-11",
  "weekday": "Wednesday",
  "sections": [
    {
      "title": "ð Good Morning!",
      "content": "Start your day...",
      "type": "motivation"
    }
  ]
}
```

## Key Sections / SeÃ§Ãµes Principais

### ð Morning Motivation / MotivaÃ§Ã£o Matinal
Positive start to your day with focus and intention.

ComeÃ§o positivo do seu dia com foco e intenÃ§Ã£o.

### ð¯ Today's Focus / Foco do Dia
Top 3 priorities with space for your own tasks.

Top 3 prioridades com espaÃ§o para suas tarefas.

### â Daily Habits / HÃ¡bitos DiÃ¡rios
Track recurring daily goals for personal development.

Acompanhe metas recorrentes para desenvolvimento pessoal.

### ð Self-Care / Autocuidado
Reminders for hydration, breaks, and work-life balance.

Lembretes para hidrataÃ§Ã£o, pausas e equilÃ­brio vida-trabalho.

### ð Evening Reflection / ReflexÃ£o Noturna
Structured reflection questions for growth and gratitude.

ReflexÃ£o estruturada para crescimento e gratidÃ£o.

## Features / Funcionalidades

- â Simple and fast / Simples e rÃ¡pido
- ð Human-readable output / SaÃ­da legÃ­vel para humanos
- ð¨ Emoji-enhanced sections / SeÃ§Ãµes com emojis
- ð Location-aware / Consciente de localizaÃ§Ã£o
- ð¾ JSON export for automation / ExportaÃ§Ã£o JSON para automaÃ§Ã£o
- ð Weekday-aware / Consciente do dia da semana

## How It Works / Como Funciona

1. **Date & Location:** Gets current date and your location / ObtÃ©m data atual e sua localizaÃ§Ã£o
2. **Section Generation:** Creates 5 key sections / Cria 5 seÃ§Ãµes principais
3. **Formatting:** Structures output for easy reading / Estrutura saÃ­da para leitura fÃ¡cil
4. **Saving:** Exports to JSON for integrations / Exporta para JSON para integraÃ§Ãµes

## Use Cases / Casos de Uso

### Personal Productivity / Produtividade Pessoal

Start each morning with a structured briefing to set focus and priorities.

Comece cada manhÃ£ com um briefing estruturado para definir foco e prioridades.

### Personal Development / Desenvolvimento Pessoal

Use habit tracking and evening reflection to build self-awareness and growth.

Use rastreamento de hÃ¡bitos e reflexÃ£o noturna para construir autoconsciÃªncia e crescimento.

### Remote Work / Trabalho Remoto

Maintain structure and self-care while working from home with briefings and breaks.

Mantenha estrutura e autocuidado enquanto trabalha de casa com briefings e pausas.

### Well-being / Bem-Estar

Stay mindful of self-care with regular hydration and break reminders.

Mantenha-se consciente do autocuidado com lembretes regulares de hidrataÃ§Ã£o e pausas.

## Philosophy / Filosofia

This skill follows minimal productivity principles:
- Focus on what matters / Foque no que importa
- Simple over complex / Simples sobre complexo
- Consistency > intensity / ConsistÃªncia > intensidade
- Progress, not perfection / Progresso, nÃ£o perfeiÃ§Ã£o

## Resources / Recursos

### scripts/daily_briefing.py
Main script that generates daily briefings with all sections.

Script principal que gera briefings diÃ¡rios com todas as seÃ§Ãµes.

### references/productivity.md
Tips and techniques for personal productivity and habit formation.

Dicas e tÃ©cnicas para produtividade pessoal e formaÃ§Ã£o de hÃ¡bitos.

## Dependencies / DependÃªncias

**None!** / **Nenhuma!**

Uses only Python standard library - no external dependencies required.

Usa apenas biblioteca padrÃ£o do Python - sem dependÃªncias externas necessÃ¡rias.

## Tips / Dicas

### Morning Routine / Rotina Matinal

- Read your briefing while having coffee / Leia seu briefing enquanto toma cafÃ©
- Fill in priorities the night before / Preencha prioridades na noite anterior
- Keep it simple - max 3 priorities / Mantenha simples - mÃ¡x 3 prioridades

### Evening Routine / Rotina Noturna

- Spend 5 minutes on reflection / Gaste 5 minutos na reflexÃ£o
- Write down tomorrow's priority / Anote a prioridade de amanhÃ£
- Practice gratitude daily / Pratique gratidÃ£o diariamente

### Building Habits / Construindo HÃ¡bitos

- Start with 1-2 habits / Comece com 1-2 hÃ¡bitos
- Focus on consistency, not intensity / Foque na consistÃªncia, nÃ£o na intensidade
- Track visually (use â/â) / Acompanhe visualmente (use â/â)

## Customization / PersonalizaÃ§Ã£o

### Adding New Sections / Adicionando Novas SeÃ§Ãµes

Edit `scripts/daily_briefing.py` and add to the `generate_briefing()` function.

Edite `scripts/daily_briefing.py` e adicione Ã  funÃ§Ã£o `generate_briefing()`.

### Modifying Sections / Modificando SeÃ§Ãµes

Each section has: title, content, type. Customize as needed.

Cada seÃ§Ã£o tem: tÃ­tulo, conteÃºdo, tipo. Personalize conforme necessÃ¡rio.

## License / LicenÃ§a

MIT License - Use freely for personal and commercial purposes.
LicenÃ§a MIT - Use livremente para fins pessoais e comerciais.

## Credits / CrÃ©ditos

Created by **Gustavo (GustavoZiaugra)** with OpenClaw
Criado por **Gustavo (GustavoZiaugra)** com OpenClaw

- Simple productivity framework / Framework de produtividade simples
- Personal well-being focus / Foque em bem-estar pessoal
- Minimal and functional approach / Abordagem minimalista e funcional

---

**Find this and more OpenClaw skills at ClawHub.com**
**Encontre este e mais skills do OpenClaw em ClawHub.com**

â­ **Star this repository if you find it useful!**
**â­ DÃª uma estrela neste repositÃ³rio se vocÃª achar Ãºtil!**

ð **Your personal assistant, just for you.**
ð **Seu assistente pessoal, sÃ³ para vocÃª.**
