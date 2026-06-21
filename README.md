# REVISÉNIOR

Apoio à revisão de medicação no idoso polimedicado, em medicina geral e familiar, com base nos critérios **STOPP/START versão 3**.

A ferramenta recebe a idade, o sexo, a função renal (TFGe) e a lista de medicação e diagnósticos, e **sinaliza** medicação potencialmente inapropriada (STOPP) e omissões de prescrição (START), com o critério e a fundamentação. O médico **decide** cada sinalização (Suspende, Inicia, Reavaliar, Mantém) e a app gera uma nota pronta a colar no **Plano (P) do SOAP**.

É um ficheiro único, sem instalação e sem dependências externas.

---

## Aviso

- **Apoio à decisão, não decisão.** A ferramenta sinaliza; não prescreve, não suspende e não substitui o juízo clínico. Cada achado requer apreciação e decisão do médico (human-in-the-loop).
- **Apenas dados sintéticos.** Não introduza dados identificáveis de doentes. A app não guarda qualquer informação (RGPD, Regulamento (UE) 2016/679; dados de saúde como categoria especial).
- **Enquadramento.** Software de apoio à decisão com finalidade terapêutica pode qualificar-se como dispositivo médico (Regulamento (UE) 2017/745, Regra 11). Esta versão destina-se a uso interno de apoio e a fins demonstrativos e educativos.

---

## Como usar

1. Preencha a idade, o sexo e a TFGe. A TFGe pode ser estimada por CKD-EPI 2021 a partir da creatinina.
2. Cole a medicação e os diagnósticos (vários de uma vez, um por linha) e clique em **Adicionar**.
3. Clique em **Analisar medicação**.
4. Tome a decisão em cada sinalização e clique em **Gerar / atualizar** para obter a nota do Plano. Use **Copiar** para a colar no SOAP.

### Modo de funcionamento da IA

- **Com IA verdadeira:** funciona quando a app é aberta dentro do ambiente Claude.
- **Modo demonstração (sem IA):** ative a opção *Modo demonstração* e carregue um caso de exemplo. Mostra achados pré-calculados, sem ligação à IA. É este o modo que funciona na versão pública publicada no GitHub Pages, e serve de plano B numa apresentação.

---

## Como publicar no GitHub Pages

1. Crie um repositório público (por exemplo, `revisenior`).
2. Carregue o ficheiro `index.html` (e este `README.md`).
3. Em **Settings → Pages**, escolha *Deploy from a branch*, ramo `main`, pasta `/ (root)`, e guarde.
4. Ao fim de cerca de um minuto fica disponível em `https://SEU-UTILIZADOR.github.io/revisenior/`.
5. Gere um QR code para esse endereço para a parte de replicabilidade.

> Na versão pública, a chamada à IA não autentica. Use o **modo demonstração** com um caso de exemplo. A demonstração com IA verdadeira faz-se a partir do ambiente Claude.

---

## Referencial clínico

Critérios STOPP/START, versão 3 — O'Mahony D. et al., *STOPP/START criteria for potentially inappropriate prescribing in older people: version 3*. Eur Geriatr Med. 2023;14:625–632.

Implementação parcial e ilustrativa, para apreciação clínica. Não constitui norma nem orientação oficial.
