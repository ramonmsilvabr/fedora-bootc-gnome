# Aviso

Essa imagem é para uso pessoal, mas você pode usar ela como template para construir a sua se precisar.

# Objetivo

Possibilitar o uso do Fedora Linux sem se basear na distribuição oficial, com ajustes específicos para meu caso de uso e com o mínimo de pacotes possível.
Funcionar como um template para quem quer construir sua própria imagem.

# Informações

- Imagem base: `quay.io/fedora/fedora-bootc` **Fedora Linux (bootc)**.
- Versão distribuída atualmente: 45 (Forty Five)
- Compositor: Mutter 51.x
- Ambiente Desktop: GNOME Shell 51.x
- Firmware: Fechados/distribuídos pelo linux-firmware
- Drivers: Open Source pelo Mesa3D
- Módulos carregados: **ntsync**

# Construção local

Se desejar testar esse modelo para construir a imagem no podman local, siga as sessões abaixo.

## Instalação personalizada

Puxe a imagem e compile pelo podman, após terminar faça o switch via bootc.

```
git clone https://github.com/ramonmsilvabr/fedora-bootc-gnome.git
sudo podman pull quay.io/fedora/fedora-bootc:45
sudo podman build --build-arg FEDORA_VERSION=45 --build-arg IMAGE_VERSION=$(date +%Y%m%d).0 -t fedora-bootc-gnome-nvidia . -f builds/open-source/Containerfile
sudo bootc switch --transport containers-storage localhost/fedora-bootc-gnome:latest
```

## Instalação da ISO

Você pode substituir o `CONTAINER_NAME` pelo fork da sua imagem se está num outro repositório git
Construídas localmente com o podman e o Image Builder. Faça o processo de criação da ISO na raiz do projeto depois de cloná-lo
```
git clone https://github.com/ramonmsilvabr/fedora-bootc-gnome.git
cd fedora-bootc-gnome
mkdir output
sudo podman build -t localhost/bootc-generic-iso-rawhide:latest \
  --build-arg CONTAINER_NAME=localhost/fedora-bootc-gnome:latest \
  -f ./image-builder/Containerfile
sudo podman run --rm --privileged   -v ./output:/output   -v ./iso/config.toml:/config.toml:ro   -v /var/lib/containers/storage:/var/lib/containers/storage   ghcr.io/osbuild/image-builder-cli:latest   build --bootc-ref localhost/bootc-installer:latest         --bootc-default-fs ext4 --blueprint /config.toml bootc-generic-iso-rawhide
```

## Assinatura das imagens

As imagens publicadas são assinadas com [cosign](https://github.com/sigstore/cosign). O par de chaves **não é gerado no repositório** nem pelo workflow: ele é criado localmente, em um diretório fora do clone.

- Somente a chave pública é versionada, em `pki/cosign/cosign.pub`.


Para usar este repositório como template, gere o seu próprio par e ajuste os endereços das imagens em `/pki/signing/`:

```
mkdir -p -m 700 ~/cosign-keys
cd ~/cosign-keys
cosign generate-key-pair
cp cosign.pub /caminho/para/fedora-bootc-gnome/pki/cosign/cosign.pub
gh secret set COSIGN_PRIVATE_KEY -R usuario/repositorio < cosign.key
gh secret set COSIGN_PASSWORD -R usuario/repositorio
```

## Observações

- A imagem local não possui suporte para Secure Boot e assinatura do registro, para isso você precisa realizar um fork do projeto.

# Fork de repositório

## Instalação via bootc

Apenas faça um switch para a imagem.

```
sudo bootc switch <registro>/fedora-bootc-gnome:latest
```
## Instalação da ISO

Gere a ISO com o código fonte do image-builder.

```
git clone https://github.com/ramonmsilvabr/fedora-bootc-gnome.git
cd fedora-bootc-gnome
mkdir output
sudo podman build -t localhost/bootc-generic-iso-rawhide:latest \
  --build-arg CONTAINER_NAME=<registro>/fedora-bootc-gnome:latest \
  -f ./image-builder/Containerfile
sudo podman run --rm --privileged   -v ./output:/output   -v ./iso/config.toml:/config.toml:ro   -v /var/lib/containers/storage:/var/lib/containers/storage   ghcr.io/osbuild/image-builder-cli:latest   build --bootc-ref localhost/bootc-installer:latest         --bootc-default-fs ext4 --blueprint /config.toml bootc-generic-iso-rawhide
```

## Assinatura da imagem

Gere as chaves localmente e importe a pública para o repositório, enquanto as senhas e as chaves ficam sem **Secrets**.

```
mkdir -p -m 700 ~/cosign-keys
cd ~/cosign-keys
cosign generate-key-pair
cp cosign.pub /caminho/para/fedora-bootc-gnome/pki/cosign/cosign.pub
gh secret set COSIGN_PRIVATE_KEY -R usuario/repositorio < cosign.key
gh secret set COSIGN_PASSWORD -R usuario/repositorio
```

- Se preferir, pode atribuir manualmente:
  - A chave privada fica no secret `COSIGN_PRIVATE_KEY`.
  - A senha da chave fica no secret `COSIGN_PASSWORD`.

# Pacotes extras 

## Flatpaks

- Remove o remoto Fedora uma vez após a instalação
- Instala o repositório do [Flathub](https://flathub.org/).
- Apenas dois flatpaks são inclusos:
    - **Mozilla Firefox**: Permite navegar na Web para fazer as instalações
    - **Save Desktop**: Restaura todos os outros apps.

## RPMs

Todos os pacotes RPMs que são necessários para o funcionamento básico do sistema já estão inclusos, a cada novo pacote é adicionado dentro da pasta `packages` separados por quebra de linha.

# Nota

Você pode utilizar o código desse modelo livremente, não há restrições contanto que a imagem subsequente também respeite as licenças Open Source.