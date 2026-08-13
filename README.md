# Tomo de Magia OD2

Modulo para Foundry VTT 13 com magias do arquivo `tomo de magia.xlsx`, separado das magias nativas do sistema `olddragon2e`.

## Uso

1. Copie a pasta `tomo-de-magia-od2` para `Data/modules/`.
2. Ative o modulo no mundo.
3. Ao abrir o mundo como GM, o modulo popula automaticamente quatro compendios:
   - **Tomo de Magia: Arcanas por Circulo**
   - **Tomo de Magia: Arcanas por Escola**
   - **Tomo de Magia: Divinas por Circulo**
   - **Tomo de Magia: Divinas por Esfera**
   - **Tomo de Magia: Selvagens por Circulo**
   - **Tomo de Magia: Magias de Missao**
   - **Tomo de Magia: Cooperativas por Circulo**
   - **Tomo de Magia: Tabelas**
   - **Tomo de Magia: Regras e PDFs**
4. O compendio de tabelas inclui **Variacao de Nivel (Tabela 1.1)**, **Resultado de Surto Selvagem (Tabela 1.2)** e **Exigencias para Magos Especialistas (Tabela 1.3)** na area de tabelas do Foundry.
5. Nos compendios por circulo, as pastas sao os niveis/circulos.
6. Nos compendios por escola ou esfera, as pastas principais sao escolas/esferas e as subpastas sao niveis/circulos.
7. Na aba **Compendios**, abra o compendio desejado e arraste a magia para a ficha, como nas magias nativas do OD2.
8. Opcionalmente, abra o diretorio de Itens e clique em **Tomo de Magia** para usar filtros por circulo, escola e esfera.

## Magias selvagens

Magias com o campo `Selvagem` na planilha tambem aparecem no compendio **Tomo de Magia: Selvagens por Circulo**.

Quando uma magia selvagem e lancada pela ficha, o modulo rola 1d20, consulta a **Tabela 1.1 - Variacao de Nivel** pela linha do circulo da magia e envia ao chat o nivel real resultante. Se o resultado indicar Surto Selvagem, o modulo rola 1d100 e consulta a **Tabela 1.2 - Resultado de Surto Selvagem** automaticamente. Esse efeito so acontece para magias selvagens.

## Magias divinas especiais

Magias divinas com `Círculo = missão` na planilha sao cadastradas como magias divinas de 1º circulo para compatibilidade com a ficha do OD2. Elas tambem aparecem no compendio **Tomo de Magia: Magias de Missao**.

Magias divinas com `*` no nome sao marcadas como cooperativas e tambem aparecem no compendio **Tomo de Magia: Cooperativas por Circulo**. Elas continuam aparecendo nos compendios divinos normais.

## Regras e PDFs

O modulo inclui os PDFs em `assets/pdfs/` para consulta no Foundry:

- `tomo-da-magia-arcana-od2.pdf`
- `tomo-de-magia-divina-od2.pdf`

Ao abrir o mundo como GM, o modulo tambem cria entradas publicas de diario na pasta **Tomo de Magia - Regras**:

- **Regras de Magia Divina**: paginas 7 a 23 do Tomo de Magia Divina.
- **Regras de Magia Arcana**: paginas 7 a 25 do Tomo da Magia Arcana.
- **PDFs do Tomo de Magia**: links para abrir os PDFs.

As magias sao criadas como itens `spell` do OD2, usando `system.arcane` ou `system.divine` para o circulo. Os campos adicionais ficam em `flags.tomo-de-magia-od2`:

- `tradicao`
- `circulo`
- `escolas`
- `esferas`
- `fonte`
- `pagina`
- `elemental`
- `selvagem`
- `darkSun`

## Licenciamento e conformidade com o SRD

Este módulo está em conformidade com o Documento de Referência do Sistema (SRD) do **Old Dragon 2ª Edição** e observa as diretrizes oficiais de uso e licenciamento publicadas pela Buró Editora.

Para conhecer os termos, as permissões e as condições aplicáveis à criação de conteúdo compatível com Old Dragon, consulte a página oficial de [Licenciamento do Old Dragon](https://olddragon.com.br/licenciamento).
