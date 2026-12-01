<div align="center">

# Ecossistema Jura

**Sistema de gestão, atendimento no WhatsApp com IA e câmeras com visão computacional,<br/>
feitos sob medida pra uma oficina de verdade: o Jura Auto Center, em Araras/SP.**

![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-3ecf8e?logo=supabase&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-ea4b71?logo=n8n&logoColor=white) ![Claude](https://img.shields.io/badge/Claude-d97757?logo=anthropic&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776ab?logo=python&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ed?logo=docker&logoColor=white)

</div>

> Aqui ficam só documentação e imagens.
> O código de cada parte fica em repositórios privados, e os prints usam dados de demonstração ou têm placas, pessoas e valores borrados.

---

## Em números

| | |
|---|---|
| **18 mil+** | ordens de serviço migradas do sistema antigo (SisMaster) |
| **03/11/2026** | dia em que a loja deixou o sistema antigo e passou a rodar só no novo |
| **362** | notas fiscais emitidas pelo próprio sistema nas duas primeiras semanas (145 NF-e e 217 NFS-e) |
| **~10 s** | pra primeira resposta no WhatsApp, a qualquer hora |
| **300** | conversas reais usadas de prova antes de qualquer mudança no bot ir pro ar |
| **70%** | das vendas da maquininha ligadas sozinhas aos pagamentos das OS |
| **380** | passagens por elevador registradas com horário pela câmera nas duas primeiras semanas |
| **750+** | testes automatizados no sistema de gestão |

<sub>Números do relatório do projeto (3 a 14/11/2026) e dos repositórios.</sub>

---

## Como tudo se conecta

<p align="center">
  <img src="assets/diagramas/arquitetura.webp" alt="Arquitetura do ecossistema Jura" width="100%" />
</p>

Um cliente, do anúncio até a volta pra próxima revisão:

1. **Chega pelo anúncio ou pelo site.** O botão do [site](https://juraautocenter.com.br) abre o WhatsApp com a mensagem pronta, e o Jurinha já sabe de onde veio.
2. **O Jurinha atende no WhatsApp.** Entende texto, áudio, foto e PDF, pergunta só o que falta (medida do pneu, serviço, carro) e repassa pra recepção com o pedido organizado. Preço ele nunca passa: isso é com o atendente.
3. **A recepção abre a OS no sistema.** O pedido do WhatsApp aparece na tela, com o histórico do carro pela placa.
4. **O carro sobe no elevador e a câmera percebe sozinha.** O programa das câmeras identifica o carro, ocupa o elevador no sistema e a TV da oficina atualiza na hora.
5. **Serviço pronto, OS concluída.** O estoque baixa sozinho, a nota fiscal (NF-e ou NFS-e) sai do próprio sistema e o pagamento é conferido com a maquininha.
6. **Meses depois, o lembrete de retorno.** Quando chega a hora da próxima revisão, o Jurinha manda o lembrete, e o ciclo recomeça.

---

## Sistema de gestão

O coração do ecossistema. Substituiu o ERP antigo da loja: ordem de serviço, orçamento, pátio com elevadores, estoque e compras, clientes e veículos, caixa e movimento do dia, notas fiscais, maquininha, lembretes de retorno e avisos. Funciona no computador da recepção, no celular e no iPad, e na TV da oficina.

<table>
  <tr>
    <td width="50%"><img src="assets/sistema/ordens-de-servico.webp" alt="Lista de ordens de serviço" /></td>
    <td width="50%"><img src="assets/sistema/ordem-de-servico.webp" alt="Ordem de serviço aberta" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Ordens de serviço</sub></td>
    <td align="center"><sub>Ordem de serviço: serviços, peças e revisão grátis do alinhamento</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/sistema/elevadores.webp" alt="Tela de elevadores" /></td>
    <td width="50%"><img src="assets/sistema/tv-oficina.webp" alt="TV da oficina" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Elevadores na recepção</sub></td>
    <td align="center"><sub>TV da oficina, em tempo real</sub></td>
  </tr>
</table>

<p align="center">
  <img src="assets/sistema/movimento-do-dia.webp" alt="Movimento do dia" width="80%" /><br/>
  <sub>Movimento do dia</sub>
</p>

- Migração gradual: duas semanas de convivência com o sistema antigo antes da virada.
- NF-e e NFS-e Nacional emitidas direto do sistema; vendas da Rede conferidas com os pagamentos das OS.
- Contas por pessoa, em três perfis; custo e margem invisíveis pra recepção, com a regra imposta no banco.
- Tudo em tempo real: a OS mudou numa tela, muda nas outras e na TV.
- Servidor MCP só de leitura, pra consultar o sistema com IA sem poder alterar nada.

<sub>Next.js · TypeScript · Tailwind · Supabase (PostgreSQL, RLS, Realtime, Auth) · Vercel · Raspberry Pi na TV</sub>

<details>
<summary><b>Um pedaço do código</b>: a TV atualiza sozinha quando um elevador muda</summary>

```ts
// TV da oficina: escuta o banco e redesenha o elevador na hora, sem recarregar a página
useEffect(() => {
  const canal = supabase
    .channel("painel-tv")
    .on("postgres_changes", { event: "*", schema: "public", table: "elevadores" }, (mudanca) => {
      const elevador = mudanca.new as Elevador;
      setElevadores((lista) => lista.map((e) => (e.id === elevador.id ? elevador : e)));
    })
    .subscribe();
  return () => void supabase.removeChannel(canal);
}, []);
```

<sub>Trecho simplificado.</sub>
</details>

---

## Jurinha: atendimento no WhatsApp

O assistente que atende no número oficial da loja. A IA entende a mensagem e devolve os dados organizados; quem decide a resposta são regras no código, com travas antes de enviar.

<table>
  <tr>
    <td width="42%" valign="top"><img src="assets/diagramas/fluxo-jurinha.webp" alt="Fluxo de uma mensagem no Jurinha" /></td>
    <td width="58%" valign="top"><img src="assets/jurinha/fluxo-n8n.webp" alt="Fluxo do Jurinha no n8n" /></td>
  </tr>
  <tr>
    <td align="center"><sub>Caminho de uma mensagem</sub></td>
    <td align="center"><sub>O fluxo no n8n: triagem e travas antes do envio</sub></td>
  </tr>
</table>

- Áudio vira texto, foto e PDF são lidos pela IA, e mensagens seguidas são agrupadas antes de responder.
- Perguntas simples (endereço, horário, pagamento) saem por regra, sem gastar IA.
- Barreira de preço em toda mensagem que sai: o bot nunca informa valor.
- Se alguém da loja responde, o bot sai da conversa na hora.
- Lembretes de retorno de manutenção enviados aos poucos, com fila renovada toda semana e cuidado pra proteger o número.
- Toda mudança é conferida contra 300 conversas reais antes de ir pro ar.

<sub>Evolution API · n8n · Claude (Sonnet) · OpenAI (transcrição) · Supabase · Redis · Docker em servidor próprio</sub>

<details>
<summary><b>Um pedaço do código</b>: a barreira que impede o bot de passar preço</summary>

```ts
// Vale pra QUALQUER texto que sai do bot. Primeiro tira tudo que é número permitido
// (telefone, medida de pneu, ano, km, horário, placa...). Se sobrar número de 2+ dígitos
// que não veio do próprio pedido do cliente, é tratado como preço e a mensagem não sai.
export function contemPreco(texto: string, permitidos: string[] = []): boolean {
  if (PRECO.some((re) => re.test(texto))) return true; // "R$", "reais", "fica 350", "uns 300"...

  let resto = texto;
  for (const re of NUMERO_PERMITIDO) resto = resto.replace(re, " ");

  const doPedido = new Set(permitidos.flatMap((p) => p.match(/\d{2,}/g) ?? []));
  return (resto.match(/\d{2,}/g) ?? []).some((n) => !doPedido.has(n));
}
```

<sub>Trecho simplificado. As listas de padrões ficam de fora.</sub>
</details>

---

## Câmeras com IA nos elevadores

Um programa no computador da loja lê o vídeo do gravador das câmeras, percebe quando um carro entra ou sai de cada elevador e atualiza o sistema e a TV sozinho.

<p align="center">
  <img src="assets/cameras/programa-cameras.webp" alt="Programa das câmeras identificando os carros nos quatro elevadores" width="100%" /><br/>
  <sub>Os quatro elevadores identificados (placas e pessoas borradas)</sub>
</p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/diagramas/fluxo-cameras.webp" alt="Fluxo do programa das câmeras" /></td>
    <td width="50%" valign="top">
      <br/>
      <b>Barato e privado</b><br/><br/>
      A cada 5 minutos ele recorta os quatro elevadores e compara com a olhada anterior usando IA local (DINOv2).
      Só o que mudou vai pra IA paga: o Claude Haiku diz se tem carro, o tipo e a cor, e o Sonnet dá o modelo olhando
      as OS abertas do dia.<br/><br/>
      Um banco de fotos local aprende com cada correção da equipe. Nenhum vídeo sai do computador da loja.<br/><br/>
      A rampa de alinhamento usa só IA local (YOLO11) pra medir o tempo de cada alinhamento.
      <br/><br/>
      <sub>Python · ffmpeg/RTSP · YOLO11 · DINOv2 (GPU) · Claude Haiku e Sonnet</sub>
    </td>
  </tr>
</table>

<details>
<summary><b>Um pedaço do código</b>: só chama a IA paga quando o elevador mudou</summary>

```python
def precisa_olhar(recorte, anterior, limite=0.92):
    """Compara o recorte do elevador com a olhada anterior usando a IA local (DINOv2).
    Parecido o bastante = nada mudou, então não gasta chamada da IA paga."""
    if anterior is None:
        return True
    atual = dinov2.embedding(recorte)
    return cosseno(atual, anterior.embedding) < limite


for elevador in ELEVADORES:
    recorte = quadro.recortar(elevador.area)
    if precisa_olhar(recorte, ultima_olhada[elevador.id]):
        fila_para_ia.append((elevador, recorte))  # Haiku: tem carro? tipo e cor
```

<sub>Trecho simplificado.</sub>
</details>

---

## Site

A porta de entrada. Site estático com uma página por serviço, SEO local e orçamento de pneu que abre o WhatsApp com a mensagem pronta. Troca de visual sozinho pela data: Black November, revisão de fim de ano no Natal, Ano Novo e volta das férias. Esse é o único repositório aberto: [sitejuraautocenter](https://github.com/oJoaoLucas/sitejuraautocenter).

<p align="center">
  <a href="https://juraautocenter.com.br"><img src="assets/site/site.webp" alt="Site do Jura Auto Center" width="80%" /></a>
</p>

---

## Linha do tempo

<p align="center">
  <img src="assets/diagramas/linha-do-tempo.webp" alt="Linha do tempo do projeto em 2026" width="100%" />
</p>

Começou em junho de 2026 como um painel pra TV dos elevadores e cresceu aos poucos até virar o sistema da loja inteira.

---

## Cuidados que valem pra tudo

- **Nada vai pro ar sem aprovação do dono.** Toda mudança passa antes por um banco de teste.
- **Cada parte enxerga só o que precisa.** O Jurinha só acessa o banco por funções próprias; as câmeras e o bot usam senhas separadas.
- **Dado de cliente protegido.** Telefone nunca vai em endereço de página; vídeo das câmeras não sai da loja; fotos apagadas em 7 dias.
- **Backup diário automático**, conferido e criptografado.

---

<div align="center">

Feito por [João Lucas](https://github.com/oJoaoLucas) · Jura Auto Center · Araras, SP

</div>
