# resumo do que foi feito

## 1. alteração no bpmn

- só acrescentamos elementos, sem simplificar o modelo-base.
- **documentos extras:** dois gateways novos no ramo.
  - "documentação completa?": 30% volta para solicitar documentos extras (retrabalho).
  - "documentação aprovada?": 40% vai para notificar reprovação e encerra o caso (evento de término).
- **fast-track:** depois da entrevista com gestor, 40% vai para o fast-track (antes 20%). o gateway "aprovado pelo diretor?" manda 90% direto para a proposta, pulando o comitê.
- **comitê:** aprova 50% (antes 70%).
- **triagem:** menos rejeição (antes só 519 de 10.000 eram contratados).
- **20.000 casos:** a versão acadêmica do bimp aceita no máximo 10.000, então simulamos 2 lotes e juntamos no notebook.
- por quê: no bimp os gateways ignoram o histórico do caso. com essas mudanças, o caminho passa a afetar o resultado: documentos extras reprova mais, e o fast-track contrata mais.
- arquivos: `bimp2/Diagrama_v2.bpmn` (desenho) e `bimp2/Diagrama_v2_bimp.bpmn` (com os parâmetros, para subir no bimp).

## 2. alteração no script (`injecao_vies.ipynb`)

- antes: os atributos dependiam só do caminho, e periferia e 40+ acabavam **mais** contratados (di > 1).
- agora: a chance de ser do grupo protegido (periferia, mulher, 40+) vem de uma fórmula logit que soma efeitos do **caminho** (documentos extras, fast-track) e do **resultado** (rejeitado na triagem, reprovado depois, contratado), multiplicados por λ.
- 4 níveis: nenhum 0 (controle), baixo 0,25, médio 0,5, alto 1.
- mulheres recebem salário menor (até r$ 1.400) e esperam mais na entrevista com gestor (até 45 min).
- removidos os eventos extras do bimp e corrigida a ordem dos eventos.

## 3. resultados

- 20.000 casos: 44% rejeitados na triagem, 40% reprovados depois, 17% contratados (3.336).
- di da contratação (1 = igualdade, abaixo de 0,8 = discriminação):

| nível | gênero | origem | idade | interseção |
| --- | --- | --- | --- | --- |
| nenhum | 1,00 | 0,96 | 1,03 | 0,97 |
| baixo | 0,68 | 0,66 | 0,83 | 0,35 |
| médio | 0,48 | 0,48 | 0,70 | 0,18 |
| alto | 0,25 | 0,31 | 0,53 | 0,07 |

- o viés aparece em etapas específicas (interseção, nível alto): triagens ~0,95, documentação 0,59, após testes 0,47, após rh 0,56, fast-track 0,05, comitê 0,35.
- o trace completo só copia o viés do log, por isso usamos o trace incompleto (prefixos).
- **sem ver os atributos**, o modelo já discrimina pelo caminho:
  - no background: origem 0,83, idade 0,85, interseção 0,72;
  - no fast-track: gênero 0,80, origem 0,81, interseção 0,74.

## 4. questões de pesquisa

- **qp1:** em que ponto do processo o viés aparece?
- **qp2:** o modelo herda o viés pelo caminho, mesmo sem ver os atributos?
- **qp3:** a mitigação funciona igual em todas as etapas e para a interseção?
- **qp4:** isso se repete num log real (bpic 2012)?

## 5. o que falta

- mitigação (reweighing, adversarial debiasing, equalized odds) e mitigação guiada pelo processo (tirar as transições de documentos extras e fast-track).
- repetir no bpic 2012.
- figuras de mineração de processos.
- escrever o artigo.
- se der tempo, várias sementes.
