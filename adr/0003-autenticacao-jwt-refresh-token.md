# ADR-0003: Autenticação com JWT e refresh token rotativo

- **Status:** Aceita
- **Data:** 2026-12-01 (registro retroativo de decisão já implementada)
- **Issue:** #33

## Contexto

Web e mobile consomem a mesma API. O mobile não trabalha bem com cookies de sessão e precisa manter o usuário logado por longos períodos em campo, com conexão intermitente.

## Decisão

Usar **JWT Bearer** de curta duração, assinado com `JwtSettings__SecretKey`, e **refresh token** opaco, guardado apenas como hash na tabela `RefreshTokens`, com rotação a cada uso (`POST /api/auth/refresh`) e revogação. Senhas com **BCrypt**. Login por e-mail (`/api/auth/login`) no web e por CPF (`/api/auth/login/cpf`) no mobile. No cliente: `localStorage`/`sessionStorage` no web e `expo-secure-store` no mobile; interceptors renovam o token de forma transparente.

## Consequências

- API sem estado de sessão; escala horizontalmente.
- Roubo de refresh token é detectável pela rotação.
- Revogar um JWT já emitido exige esperar a expiração (mitigado pela duração curta).
- O mesmo segredo também assina os links públicos de proposta, então precisa ser forte em produção.
