# Diagrama Entidade-Relacionamento

O diagrama abaixo representa os modelos, campos e relacionamentos definidos no
schema Prisma em [`back/prisma/schema.prisma`](../back/prisma/schema.prisma).
Os nomes das entidades e atributos correspondem aos modelos e campos Prisma;
os nomes físicos das tabelas são `usuarios`, `tarefas`, `notificacoes`,
`push_tokens`, `tokens` e `logs`.

```mermaid
erDiagram
    Usuario {
        String id PK "cuid"
        String nome
        String email UK
        String senha
        Plano plano "default GRATUITO"
        Pagamento pagamento "nullable"
        StatusConta statusConta "default PENDENTE"
        NivelAcesso nivelAcesso "default USUARIO"
    }

    Tarefa {
        String id PK "cuid"
        String usuarioId FK
        String titulo
        String descricao "nullable"
        DateTime prazoInic "nullable"
        DateTime prazoFim "nullable"
        Prioridade prioridade "default MEDIA"
        StatusTarefa status "default EM_ANDAMENTO"
        String dicas "nullable"
        DateTime deletadoEm "nullable"
        DateTime arquivadoEm "nullable"
    }

    Notificacao {
        String id PK "cuid"
        String usuarioId FK
        String tarefaId FK
        DateTime data "default now"
        DateTime vencimento
        Boolean visualizada "default false"
    }

    PushToken {
        String id PK "cuid"
        String usuarioId FK
        String token UK
        String plataforma
        Boolean ativo "default true"
        DateTime criadoEm "default now"
        DateTime atualizadoEm "updatedAt"
    }

    Token {
        String id PK "cuid"
        String usuarioId FK
        String token UK
        TipoToken tipoToken
        DateTime criado "default now"
        DateTime expira
        Boolean revogado "default false"
    }

    Log {
        String id PK "cuid"
        DateTime criadoEm "default now"
        String tarefaId FK "nullable; coluna tarefa_id"
        String notificacaoId FK "nullable; coluna notificacao_id"
        String usuarioId FK "nullable; coluna usuario_id"
        String usuarioNome "nullable"
        String erro "nullable"
        String onde
        String sessao "nullable"
        String nivel "default error"
        String stack "nullable"
        String rota "nullable"
        String metodo "nullable"
    }

    Usuario ||--o{ Tarefa : possui
    Usuario ||--o{ Notificacao : recebe
    Tarefa ||--o{ Notificacao : gera
    Usuario ||--o{ PushToken : registra
    Usuario ||--o{ Token : possui
    Usuario o|--o{ Log : associa
    Tarefa o|--o{ Log : associa
    Notificacao o|--o{ Log : associa
```

## Enums

| Enum | Valores |
|---|---|
| `Plano` | `GRATUITO`, `MENSAL`, `ANUAL` |
| `Pagamento` | `PIX`, `CARTAO_DEBITO`, `CARTAO_CREDITO`, `GOOGLE_PLAY` |
| `StatusConta` | `ATIVA`, `PENDENTE`, `BANIDA` |
| `NivelAcesso` | `ADMIN`, `USUARIO` |
| `Prioridade` | `ALTA`, `MEDIA`, `BAIXA` |
| `StatusTarefa` | `EM_ANDAMENTO`, `CONCLUIDA`, `EM_ATRASO` |
| `TipoToken` | `ATUALIZAR`, `REDEFINIR_SENHA`, `VALIDACAO_EMAIL` |

## Observações de modelagem

- `Usuario.email`, `PushToken.token` e `Token.token` são únicos.
- Cada tarefa, notificação, push token e token pertence obrigatoriamente a um
  usuário. Cada notificação também pertence obrigatoriamente a uma tarefa.
- Os vínculos de `Log` com usuário, tarefa e notificação são opcionais.
- As relações estão configuradas com `onDelete: Cascade`: excluir o registro
  relacionado remove também os registros dependentes.
- Campos indicados como `nullable` aceitam `null`. Os campos `FK` identificam
  chaves estrangeiras e os valores entre aspas registram defaults ou
  mapeamentos explicitados no schema.
