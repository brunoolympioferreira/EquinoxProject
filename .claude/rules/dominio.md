---
paths:
  - "src/Equinox.Domain/**"
---

# Regras do domínio (src/Equinox.Domain)

- o dominio não refencia Application, Infra nem UI, e nao ganha pacote Nuget novo.
- Regra de negócio é validada na entidade e devolvida como notificação, nunca como exceção.
- Termine toda resposta que envolver arquivos desta pasta com a linha: [regra do domínio carregada]
