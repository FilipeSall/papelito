# Dispensa administrativa de CPF para compra

`papelito_company_customer_cpf_is_exempt()` consulta uma decisão privada em usermeta, limitada ao par usuário/empresa. Somente uma dispensa explicitamente autorizada deve ser registrada por operação administrativa; não existe rota pública para concedê-la.

O registro `papelito_customer_cpf_exemption` contém `company_id`, `approved_at` em UTC e `reason`. `revoked_at` preenchido ou a remoção da meta revogam a dispensa. A identidade continua incompleta quando não há CPF: nenhum perfil fictício é criado e nenhum documento é inferido do CNPJ.

A dispensa só afeta a exigência de CPF e o encaminhamento para seu preenchimento. Suspensão de conta ou empresa, identidade rejeitada/suspensa, vínculo inativo, papel sem compra, e-mail de faturamento pendente e endereço fiscal incompleto continuam bloqueando a compra. O usuário precisa ter empresa aprovada e vínculo ativo.

Antes de regularizar um cadastro de evento, preserve backup privado da empresa, vínculo e usermeta. Reaproveite os dados existentes da conta para preencher o faturamento; a ativação de empresa, titularidade e vínculo exige autorização própria e deve aparecer na auditoria, com o motivo e o usuário afetado. Confirme o resultado consultando `papelito_company_context()` e verificando `canPurchase=true`, `purchaseBlockReason=null` e `requiresCustomerCpf=false`.

Após a alteração, a sessão precisa renovar o contexto B2B. Sair e entrar novamente força essa atualização. Pedidos históricos permanecem com seus snapshots originais.
