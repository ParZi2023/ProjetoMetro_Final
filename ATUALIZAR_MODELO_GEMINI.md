# Como Atualizar o Modelo Gemini no Firestore

## 📋 Resumo

Se você tem uma configuração do Gemini no Firestore, ela tem **prioridade** sobre o padrão do código. Portanto, você precisa atualizar no banco de dados para usar o novo modelo `gemini-1.5-pro-002`.

## 🔍 Onde Atualizar

A função verifica a configuração nesta ordem:

1. **Por Projeto**: `projects/{projectId}/config/gemini`
2. **Global**: `app_config/gemini`
3. **Padrão do código**: `gemini-1.5-pro-002` (se não encontrar nenhuma config)

## 📝 Como Atualizar

### Opção 1: Atualizar via Firebase Console

1. Acesse o [Firebase Console](https://console.firebase.google.com/)
2. Vá em **Firestore Database**
3. Navegue até uma das opções:

#### Para atualizar por projeto:
- Coleção: `projects`
- Documento: `{seuProjectId}`
- Subcoleção: `config`
- Documento: `gemini`
- Campo: `model` → Altere para `gemini-1.5-pro-002`

#### Para atualizar globalmente:
- Coleção: `app_config`
- Documento: `gemini`
- Campo: `model` → Altere para `gemini-1.5-pro-002`

### Opção 2: Estrutura do Documento

O documento deve ter esta estrutura:

```json
{
  "enabled": true,
  "model": "gemini-1.5-pro-002",
  "location": "us-central1",
  "temperature": 0.4
}
```

## ✅ Verificação

Após atualizar, a próxima comparação de imagens usará o novo modelo. Você pode verificar nos logs da Cloud Function se o modelo correto está sendo usado.

## 🚨 Importante

- Se você **não tem** uma configuração no Firestore, o código já usa `gemini-1.5-pro-002` por padrão
- Se você **tem** uma configuração, ela será usada e você precisa atualizar manualmente
- A temperatura também pode ser atualizada para `0.4` se desejar

