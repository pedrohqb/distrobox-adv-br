# distrobox-adv-br

> **Em modo de manutenção.** O distrobox-adv-br passa a receber só correções e será **arquivado no início de 2027**. O caminho recomendado agora é o [**Tessera**](https://github.com/pedrohqb/tessera), projeto irmão, sem contêiner: ele leva aos aplicativos em Flatpak e aos instalados pela distribuição tudo o que este contêiner oferece. São os drivers SafeSign (GD Burti), SafeNet e SerproID (e ainda o do ePass2003, que o contêiner não tem), com o OpenSC embutido, para PJeOffice Pro, Firefox, Chromium, Papers, Okular e outros. E também o Lacuna Web PKI e os WebSigner da Softplan e da Certisign, como extensões, nos navegadores em Flatpak.
>
> [![Get it on FlatPark](https://flatpark.org/badges/get-it-on-flatpark.svg)](https://flatpark.org/apps/io.github.pedrohqb.Tessera/)
>
> **Exceção:** o Tessera depende de um p11-kit 0.25.6 ou mais novo no sistema. No Debian 12 e 13, no LMDE 6 e 7, no MX Linux 23 e 25, no Ubuntu 24.04 e nas derivadas dele (Linux Mint 22, Zorin OS 18, Pop!_OS 24.04), a assinatura não funciona por ele, e este projeto continua sendo o caminho até o arquivamento. No MX Linux 25, o p11-kit 0.26 do repositório de testes do MX resolve, e o Tessera passa a funcionar; no Ubuntu 26.04, que já traz o p11-kit 0.26, o Tessera funciona. Veja a [compatibilidade do Tessera](https://github.com/pedrohqb/tessera/blob/main/docs/compatibility.md).

Trata-se de arquivo assemble para criar contêiner via distrobox com pacotes que fornecem ambiente para uso de certificado digital por advogados no Brasil em distribuições populares e recentes de Linux. 

Estão incluídos:

1) Driver denominado Safesign necessário para uso do token GD Burti, atualmente o mais utilizado pela advocacia;

2) Driver denominado SafeNet necessário para uso do token SafeNet 5100, o segundo mais utilizado pela advocacia;

3) Driver denominado SerproID, necessário para uso do certificado digital na nuvem da Serpro;
  
4) PJeOffice Pro, utilizado para assinatura eletrônica de documentos do sistema PJe, fornecido pelo Conselho Nacional de Justiça - CNJ;
   
5) Papers, utilizado para assinar documentos com certificado digital ou validar documentos já assinados;
   
6) Lacuna Webpki e Softplan Websigner, utilizados para assinatura eletrônica de documento em sistemas SAJ, fornecido pela Softplan;
   
7) Certisign WebSigner, utilizado no portal de assinatura eletrônica da OAB;

8) Firefox, utilizado para acessar sítios de internet, especialmente aqueles que demandam acesso ao token de certificado digital de modo direto, tais como Projudi e eproc; e
   
9) Chromium, utilizado para acessar sítios de internet, especialmente aqueles que demandam acesso ao token de certificado digital de modo direto, tais como Projudi e eproc.

![Exemplo de aplicações funcionando](https://raw.githubusercontent.com/pedrohqb/distrobox-adv-br/refs/heads/main/screenshots/screenshot1.png)

---

## Instalação

1. Primeiramente, é necessário instalar o distrobox e podman em sua distribuição, além dos pacotes pcsc-lite e ccid - caso já não os tenha -, necessários para que seu sistema possa acessar o token.

Debian, Ubuntu, Linux Mint e MX Linux:

```bash
sudo apt install pcscd libccid distrobox podman
```

Fedora tradicional (Workstation, KDE Plasma Desktop, etc.):

```bash
sudo dnf install distrobox podman
```

Fedora atômico (Silverblue, Kinoite, etc.):

```bash
sudo rpm-ostree install distrobox
```

Arch Linux, Manjaro, BigLinux, EndeavourOS e CachyOS:
  
```bash
sudo pacman -S distrobox podman pcsclite ccid
```

openSUSE Tumbleweed:

```bash
sudo zypper in distrobox podman pcsc-ccid
```

**OBS:** Distribuições como Bluefin, Aurora e Bazzite já vêm com distrobox pré-instalado no sistema.

2. Habilitar o pcsc-lite no sistema caso já não esteja:
   
```bash
sudo systemctl enable --now pcscd.service
```

**OBS:** Caso utilize uma distribuição sem systemd (com, por exemplo, openrc, runit ou sysvinit), habilitar o pcsc-lite de acordo com o gerenciador de serviços utilizado.

3. Instalar o distrobox-adv-br mediante o comando abaixo:

```bash
distrobox-assemble create --file https://raw.githubusercontent.com/pedrohqb/distrobox-adv-br/refs/heads/main/distrobox-adv-br
```
**OBS:** Se utilizar Ubuntu 24.04 LTS ou qualquer distribuição derivada, como Linux Mint 22, Zorin OS 18 ou Pop!_OS 24.04, bem como se utilizar Bluefin LTS, a instalação deve ser feita mediante o comando abaixo:

```bash
wget -P ${HOME}/Downloads https://raw.githubusercontent.com/pedrohqb/distrobox-adv-br/refs/heads/main/distrobox-adv-br-legado && distrobox-assemble create --file $HOME/Downloads/distrobox-adv-br-legado
```

---

## Uso

Terminada a instalação, os aplicativos acima mencionados estarão disponíveis para acesso no menu ou equivalente de seu ambiente desktop devidamente identificados com o nome do projeto entre parênteses. Por exemplo: **Firefox-ESR (on distrobox-adv-br)**. 

Os tokens SafeNet e Safesign já estão habilitados no Firefox; o certificado na nuvem SerproID é configurado automaticamente no Firefox após sua instalação na máquina. 

---

## Configuração Lacuna Webpki, Softplan Websigner e Certisign WebSigner

Para configurar o Lacuna Webpki, Softplan Websigner e Certisign WebSigner, é necessário seguir as instruções a seguir:

1) Instalar no Firefox e/ou no Chromium o plugin para cada um deles acessando os seguintes sítios: a) https://get.webpkiplugin.com/, para Lacuna Webpki; b) https://websigner.softplan.com.br/, para Softplan Websigner; e c) https://get.websignerplugin.com/, para Certisign Websigner;
  
2) Abrir o plugin no Firefox ou Chromium;
  
3) Acessar a aba "Cripto Dispositivos";
   
4) Em "Dispositivos criptográficos (PKCS #11), habilitar as opções "Tokens SafeNet" e "Dispositivos SafeSign AET";
   
5)  Em "Opções personalizadas", no campo "Nome do arquivo SO (com extensão), adicionar "/lib/libneoidp11.so" (sem aspas) e apertar o sinal de "+".
   
---

## Desinstalação

Para desinstalar (inclusive para  fazer uma reinstalação limpa), basta rodar os seguintes comandos:

```bash
distrobox rm distrobox-adv-br
```

```bash
rm -rf ~/.distrobox-adv-br
```

---

## Suporte

Havendo qualquer dificuldade no uso de ferramenta, forneça um issue e peça suporte no grupo oficial no [`Telegram`](https://t.me/advogados_linux).
