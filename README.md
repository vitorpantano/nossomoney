# 💚 Nosso Money · Vitor & Thais

Aplicativo web (mobile-first) para a **gestão financeira do casal**: receitas e despesas de cada um, dashboard do mês, histórico, gráficos e um mural de recados.

- **Frontend:** um único `index.html` com HTML5 + JavaScript (sem build) + Tailwind CSS (CDN) + Chart.js + Font Awesome
- **Backend:** Firebase Authentication (e-mail/senha) + Cloud Firestore (SDK modular v11)
- **Hospedagem:** GitHub Pages (100% estático) em <https://vitorpantano.github.io/nossomoney/>
- **Android:** o app [`nossomoney-android`](https://github.com/vitorpantano/nossomoney-android) abre este mesmo site, então toda mudança aqui chega ao celular sem precisar reinstalar

---

## 📁 Estrutura de arquivos

```
nossomoney/
├── index.html        # O app inteiro: telas, estilos, login, Firebase e lógica
├── firestore.rules   # Cópia das regras de segurança publicadas no Firebase
├── SEGURANCA.md      # Como os dados estão protegidos, checklist e backup
└── README.md
```

### Dentro do `index.html`

| Trecho | O que faz |
|---|---|
| `<head>` | Tailwind (CDN) com as cores do casal (`vitor` azul, `thais` rosa), fontes Inter e Dancing Script, Chart.js e Font Awesome |
| `#loginScreen` | Tela de login (e-mail, senha e "Esqueci minha senha") que cobre o app até a pessoa entrar |
| `<aside id="sidebar">` | Menu lateral: status de sincronização, e-mail de quem entrou, botão **Sair** e as abas |
| `#tab-dashboard` | Saldo unificado, saldo de cada um, receitas e despesas do mês e gráficos |
| `#tab-lancamentos` | Tabela do mês com filtros por pessoa, tipo e status |
| `#tab-historico` | Comparador de meses e gráfico de evolução |
| `#tab-recados` | "Um Cantinho para Nós": mural de recados |
| `#tab-configuracoes` | Gerador de recorrentes, exportar CSV, zerar banco e categorias |
| `<script type="module">` | Firebase: login, leitura em tempo real (`onSnapshot`) e gravação (`setDoc`) |
| `<script>` principal | Regras de negócio: cálculos, tabelas, gráficos, modais e alertas |

## 🗄️ Modelagem do Firestore

Todos os dados ficam em **um único documento**: `financas/casal_data`.

| Campo | Conteúdo |
|---|---|
| `lancamentos` | Lista de lançamentos (abaixo) |
| `notes` | Lista de recados: `id`, `autor`, `text`, `data` (`DD/MM/AAAA`) |

Cada **lançamento**:

| Campo | Valores |
|---|---|
| `id` | Texto único (gerado a partir da data/hora) |
| `descricao` | Ex.: `"Salário"`, `"Aluguel"` |
| `valor` | Número (ex.: `3526.37`) |
| `natureza` | `Receita` \| `Despesa` |
| `quem` | `VITOR` \| `THAIS` |
| `tipo` | `PAGAMENTO` \| `VALE` |
| `status` | `PENDENTE` \| `PAGO` |
| `vencimento` | `AAAA-MM-DD` (define em que mês o lançamento aparece) |

> O app também guarda uma cópia no navegador (`localStorage`, chave `financas_vt_data`). Ela é apagada ao clicar em **Sair**.

## 🔐 Segurança

- Só entra quem tem conta criada no Firebase. O app **não tem** tela de cadastro.
- As regras do Firestore (`firestore.rules`) só liberam o documento para os **UIDs** do Vitor e da Thais. Quem tiver o link do site ou a `apiKey` não consegue ler nem alterar nada.
- O login anônimo está **desativado**.

A `apiKey` no `index.html` é pública por natureza no Firebase e **não é uma senha**. Detalhes, checklist e como fazer backup em **[SEGURANCA.md](SEGURANCA.md)**.

## ✨ Funcionalidades

- **Login:** e-mail e senha, "Esqueci minha senha" (link por e-mail) e botão **Sair**. Sessões antigas do login anônimo são descartadas automaticamente.
- **Dashboard:** saldo unificado do casal (positivo, negativo ou neutro), saldo do Vitor e da Thais, receitas e despesas do mês separadas por **Pagamento** e **Vale**, resumo por origem/destino e gráficos (receita × despesa e proporção por pessoa).
- **Alertas:** aviso de despesas **pendentes** e **vencidas** do mês.
- **Lançamentos:** criar, editar, duplicar, excluir e marcar como pago/pendente com um toque. Filtros por pessoa, tipo e status.
- **Navegação por mês:** setas, seletores de mês/ano e botão **Hoje**.
- **Histórico:** compara dois meses e mostra a evolução de receitas e despesas.
- **Recados ❤️:** mural de recados do casal.
- **Configurações:** copia os lançamentos do mês anterior (como pendentes), exporta o mês em CSV, zera o banco e mostra as categorias.
- **Modo privacidade:** o ícone de olho esconde todos os valores (`••••••`).
- **Tempo real:** o que um registra aparece na hora para o outro.
- **Modo Local:** se o Firebase não carregar, o app funciona só com a cópia do navegador e avisa no menu.

---

## 🚀 Guia rápido

1. **Firebase:** projeto `nosso-money-1737e`. A configuração do app web está no `index.html` (`firebaseConfig`).
2. **Login:** *Authentication → Método de login* com **E-mail/senha ativado** e **Anônimo desativado**.
3. **Contas:** *Authentication → Usuários → Adicionar usuário* (uma para cada pessoa). Copie o **UID** de cada uma.
4. **Regras:** *Firestore → Regras*: cole o conteúdo de `firestore.rules`, troque os UIDs de exemplo pelos reais e clique em **Publicar**.
5. **Publicação:** *Settings → Pages → Deploy from a branch → `main` / `(root)`*. Todo envio para a `main` atualiza o site em 1 ou 2 minutos.
   No Firebase, `vitorpantano.github.io` precisa estar em *Authentication → Configurações → Domínios autorizados*.

### Dicas

- **Testar no computador:** rode `python3 -m http.server 8080` na pasta e abra `http://localhost:8080` (`localhost` já é domínio autorizado no Firebase).
- **Mudou o site e o celular mostra a versão antiga?** Feche e abra o app. Na versão 1.1 do app Android ele sempre busca a versão nova. Em versões antigas, limpe o cache em *Configurações → Apps → Nosso Money → Armazenamento → Limpar cache* (não use "Limpar dados").
- **"Sem permissão" depois de entrar:** o UID da conta não está em `firestore.rules`. Confira em *Authentication → Usuários*.
- **Adicionar outra pessoa:** crie a conta no Firebase e inclua o UID dela nas regras.
