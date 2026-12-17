# 🔐 Segurança e backup

## Como os dados estão protegidos

| Camada | Proteção |
|---|---|
| **Firestore (servidor)** | As regras (`firestore.rules`) só liberam `financas/casal_data` para os dois UIDs do casal. Todo o resto está bloqueado. É esta camada que protege os dados de verdade. |
| **Authentication** | Só **E-mail/senha** está ativado. O login **anônimo está desativado**. |
| **App** | Tela de login antes de qualquer dado. Ao sair, a cópia local do navegador é apagada. |

### "A `apiKey` aparece no código. Isso é um problema?"

Não. No Firebase, o `firebaseConfig` (apiKey, projectId…) só **identifica** o projeto e sempre fica visível no navegador. Quem decide o que pode ser lido ou gravado são as **regras do Firestore**, que rodam nos servidores do Google. Esconder a chave não deixaria o app mais seguro.

### Como conferir se está protegido

Abra no navegador, **sem estar logado**:

```
https://firestore.googleapis.com/v1/projects/nosso-money-1737e/databases/(default)/documents/financas/casal_data
```

- **403 / PERMISSION_DENIED** → protegido ✅
- Aparecem os dados → as regras não estão publicadas ❌

## ✅ Checklist

- [x] Regras do Firestore restritas aos dois UIDs
- [x] Login anônimo desativado
- [x] Login com e-mail e senha no app
- [ ] Verificação em duas etapas na conta Google dona do projeto (quem entra nela pode mudar as regras)
- [ ] *Authentication → Configurações → Ações do usuário*: desmarcar **"Ativar criação (inscrição)"** (opcional: contas novas criadas pela API não acessam nada, mas assim nem são criadas)
- [ ] Senhas fortes e que não sejam usadas em outros sites
- [ ] Bloqueio de tela nos celulares (o login fica salvo no app)

## 💾 Backup

O plano gratuito (Spark) não tem exportação automática. Opções:

1. **Pelo console:** *Firestore → Dados → `financas` → `casal_data`* mostra tudo, mas não tem botão de download.
2. **Exportar Mês em CSV** (Configurações do app): salva os lançamentos de **um mês**, sem os recados.
3. **Abrindo as regras temporariamente:** não faça. Deixa o banco exposto.

> Um botão **"Baixar backup (JSON)"** dentro do app (usando o login de vocês) é a melhor forma de backup completo e ainda pode ser adicionado.

## 🕓 Histórico

- **16/12/2026:** as regras estavam públicas (`allow read, write: if true`) e o app usava login anônimo, então qualquer pessoa conseguia ler, alterar ou apagar os dados. Foi feito um backup, e o app passou a usar e-mail/senha com regras restritas aos dois UIDs. O teste do link acima passou a retornar **403**.
