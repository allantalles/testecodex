# PRD — Drive de Saúde Infantil (MVP)

## 1. Visão do produto
Criar um aplicativo para mães e responsáveis (solteiras ou não) centralizarem exames e documentos de saúde dos filhos em um único lugar, com histórico contínuo e fácil compartilhamento com médicos e escolas.

## 2. Problema
Hoje, os exames ficam espalhados entre laboratórios diferentes, cada um com seu próprio sistema e portal. Isso causa:
- perda de documentos importantes;
- dificuldade para montar o histórico clínico da criança;
- retrabalho em consultas médicas;
- risco de decisões clínicas com informação incompleta.

## 3. Objetivo do produto
Oferecer um “drive de saúde do filho” para organizar, guardar e recuperar exames rapidamente, construindo um repertório de saúde confiável ao longo do tempo.

## 4. Público-alvo
- Mães e pais de crianças de 0 a 14 anos;
- Responsáveis legais (avós, tios, cuidadores);
- Famílias com rotina frequente de exames (alergias, acompanhamento pediátrico, condições crônicas).

## 5. Proposta de valor
- **Centralização:** todos os exames em um único app;
- **Linha do tempo clínica:** visão histórica por data e tipo de exame;
- **Facilidade de acesso:** busca rápida por exame, laboratório e período;
- **Compartilhamento seguro:** enviar exame para pediatra com link temporário.

## 6. Escopo do MVP
### 6.1 Funcionalidades incluídas
1. **Cadastro e autenticação**
   - Login por e-mail/telefone;
   - Recuperação de senha.

2. **Perfil da criança**
   - Nome, data de nascimento, tipo sanguíneo, alergias e observações;
   - Suporte a múltiplos filhos por responsável.

3. **Upload e organização de exames**
   - Upload de PDF e imagem;
   - Campos: laboratório, tipo de exame, data de coleta, data de resultado;
   - Tags automáticas básicas (ex.: sangue, urina, imagem).

4. **Histórico clínico (timeline)**
   - Listagem cronológica de exames;
   - Filtros por laboratório, tipo e período;
   - Visualização do documento original.

5. **Compartilhamento**
   - Geração de link temporário com validade configurável;
   - Permissão somente leitura.

6. **Lembretes simples**
   - Notificação para novo exame/retorno;
   - Checklist de exames recorrentes.

### 6.2 Fora do escopo do MVP
- Integração direta com sistemas de laboratórios (API);
- Interpretação automatizada de resultados com IA;
- Teleconsulta;
- Emissão de receitas.

## 7. Requisitos funcionais
- RF01: Usuário deve criar conta e autenticar com segurança.
- RF02: Usuário deve cadastrar um ou mais perfis infantis.
- RF03: Usuário deve anexar exames em PDF/JPG/PNG.
- RF04: Usuário deve pesquisar exames por nome, tipo, laboratório e data.
- RF05: Usuário deve compartilhar exame com prazo de expiração.
- RF06: Usuário deve receber lembretes configuráveis.

## 8. Requisitos não funcionais
- RNF01: Dados em trânsito e em repouso criptografados.
- RNF02: Conformidade com LGPD (consentimento, exclusão e portabilidade).
- RNF03: Disponibilidade mínima de 99,5% no MVP.
- RNF04: Tempo de carregamento de tela principal < 2 segundos (rede 4G estável).
- RNF05: Backup automático diário.

## 9. Jornada principal do usuário
1. Mãe cria conta.
2. Cadastra o perfil do filho.
3. Faz upload dos exames antigos.
4. Em uma nova consulta, encontra rapidamente o histórico na timeline.
5. Compartilha exame com pediatra por link temporário.

## 10. Métricas de sucesso (MVP)
- **Ativação:** % de usuários que cadastram ao menos 1 filho e 3 exames em 7 dias.
- **Retenção 30 dias:** % de responsáveis que retornam para consultar histórico.
- **Engajamento:** média de documentos por criança.
- **Tempo de busca:** tempo médio para encontrar um exame específico.
- **NPS inicial:** satisfação com organização e segurança dos dados.

## 11. Riscos e mitigação
- **Baixa confiança em segurança:** reforçar comunicação de privacidade e criptografia.
- **Upload manual cansativo:** permitir múltiplos uploads e captura por câmera.
- **Dados incompletos:** usar campos sugeridos e lembretes de preenchimento.

## 12. Roadmap sugerido
### Fase 1 (0–2 meses)
- Cadastro, perfil infantil, upload, timeline, busca.

### Fase 2 (3–4 meses)
- Compartilhamento com expiração, lembretes e melhorias de UX.

### Fase 3 (5–6 meses)
- Integrações com laboratórios parceiros e extração automática de metadados.

## 13. Diferenciais futuros
- Carteira vacinal digital;
- Curvas de crescimento;
- Histórico de medicações;
- Área para múltiplos cuidadores com níveis de acesso.
