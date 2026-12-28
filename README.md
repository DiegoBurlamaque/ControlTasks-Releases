# Controle de Demandas — versões

Este repositório guarda apenas os **instaladores** do Controle de Demandas e
o manifesto que o aplicativo consulta para saber se existe versão nova. Não
há código-fonte aqui.

## Por que ele é separado e público

O repositório do código é privado. Baixar um arquivo de release de um
repositório privado exige um token de acesso — o que quebraria a atualização
automática justamente em quem apenas instalou o aplicativo. Por isso as
versões moram aqui, abertas.

## Instalando pela primeira vez

Baixe o `-setup.exe` da [última versão](../../releases/latest) e execute. A
instalação é por usuário, sem pedir administrador.

Depois disso o próprio aplicativo avisa quando houver versão nova.

## Os arquivos de cada release

| Arquivo | Para quê |
| --- | --- |
| `Controle de Demandas_<versão>_x64-setup.exe` | O instalador. |
| `latest.json` | Lido pelo aplicativo: versão, notas e a assinatura. |

Cada instalador é assinado. O aplicativo confere a assinatura contra a chave
pública embutida nele e recusa qualquer instalador que não bata — então um
arquivo trocado no meio do caminho não é aceito.
