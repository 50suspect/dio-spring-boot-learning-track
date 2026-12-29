# 🛡️ Melhoria de Segurança (AppSec & OWASP LLM Top 10)

Checklist de controles de segurança aplicados/documentados para endurecer a API Inteligente de Orçamento com Spring AI:

1. **Gestão de Segredos (API Keys):** nunca versionar chaves da OpenAI/provedores no `application.properties`. Usar variáveis de ambiente (`SPRING_AI_OPENAI_API_KEY`) ou cofres como AWS Secrets Manager.
2. **Validação de Upload de Áudio:** restringir tipo MIME permitido (`audio/mpeg`, `audio/wav`, `audio/mp4`) e tamanho máximo do arquivo para mitigar ataques de negação de serviço (DoS) e upload malicioso.
3. **Validação de Transações antes da Persistência:** garantir que valores financeiros sejam positivos, categorias válidas e campos obrigatórios preenchidos antes de gravar no banco (mesmo quando acionado via *Tool Calling*).
4. **Mitigação de Prompt Injection (OWASP LLM01):** separar estritamente o *system prompt* da entrada transcrita do usuário e limitar o *Tool Calling* apenas às funções estritamente necessárias (princípio do menor privilégio).
5. **Rate Limiting e Auditoria:** aplicar limitação de requisições por usuário/IP e registrar logs de auditoria das operações financeiras sem expor dados sensíveis (PII) ou credenciais.
