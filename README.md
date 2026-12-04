# Aviso

Essa imagem é para uso pessoal, mas você pode usar ela como template para construir a sua se precisar.

# Objetivo

Possibilitar o uso do Fedora Linux sem se basear na distribuição oficial, com ajustes específicos para meu caso de uso e com o mínimo de pacotes possível.

# Informações

- Imagem base: `quay.io/fedora/fedora-bootc` **Fedora Linux (bootc)**.
- Versão distribuída atualmente: 45 (Forty Five)
- Compositor: Mutter 51.x
- Ambiente Desktop: GNOME Shell 51.x
- Firmware: Fechados/distribuídos pelo linux-firmware
- Drivers: Open Source pelo Mesa3D e NVIDIA
- Módulos carregados: **ntsync**,**nvidia**

# Assinatura das imagens

As imagens publicadas são assinadas com [cosign](https://github.com/sigstore/cosign). O par de chaves **não é gerado no repositório** nem pelo workflow: ele é criado localmente, em um diretório fora do clone.

- Somente a chave pública é versionada, em `pki/cosign/cosign.pub`.
- A chave privada fica no secret `COSIGN_PRIVATE_KEY`.
- A senha da chave fica no secret `COSIGN_PASSWORD`.

Para usar este repositório como template, gere o seu próprio par e ajuste os endereços das imagens em `signing/`:

```
mkdir -p -m 700 ~/cosign-keys
cd ~/cosign-keys
cosign generate-key-pair
cp cosign.pub /caminho/para/fedora-bootc-gnome/pki/cosign/cosign.pub
gh secret set COSIGN_PRIVATE_KEY -R usuario/repositorio < cosign.key
gh secret set COSIGN_PASSWORD -R usuario/repositorio
```

# Pacotes

## Flatpaks

- Remove o remoto Fedora uma vez após a instalação
- Instala o repositório do [Flathub](https://flathub.org/).
- Apenas dois flatpaks são inclusos:
    - **Mozilla Firefox**: Permite navegar na Web para fazer as instalações
    - **Save Desktop**: Restaura todos os outros apps.



# Instalação

Puxe a imagem e compile pelo podman, após terminar faça o switch via bootc.

```
sudo podman pull quay.io/fedora/fedora-bootc:45
sudo podman build --build-arg FEDORA_VERSION=45 --build-arg IMAGE_VERSION=$(date +%Y%m%d).0 -t fedora-bootc-gnome-nvidia . -f builds/nvidia/Containerfile
sudo bootc switch --transport containers-storage localhost/fedora-bootc-gnome-nvidia:latest
```
## ISOs

Construídas localmente com o podman e o Image Builder. Faça o processo de criação da ISO na raiz do projeto depois de cloná-lo
```
git clone https://github.com/ramonmsilvabr/fedora-bootc-gnome.git
cd fedora-bootc-gnome
mkdir output
sudo podman build -t localhost/bootc-generic-iso-rawhide:latest \
  --build-arg CONTAINER_NAME=ghcr.io/ramonmsilvabr/fedora-bootc-gnome-nvidia:latest \
  -f ./image-builder/Containerfile
sudo podman run --rm --privileged   -v ./output:/output   -v ./iso/config.toml:/config.toml:ro   -v /var/lib/containers/storage:/var/lib/containers/storage   ghcr.io/osbuild/image-builder-cli:latest   build --bootc-ref localhost/bootc-installer:latest         --bootc-default-fs ext4 --blueprint /config.toml bootc-generic-iso-rawhide
```
