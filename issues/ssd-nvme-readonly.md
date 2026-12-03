# 🚨 SSD NVMe entrando em Modo Somente Leitura (Read-Only)

![OS](https://img.shields.io/badge/OS-Linux%20Mint-green)
![Hardware](https://img.shields.io/badge/CPU-AMD%20Ryzen%207735HS-red)
![Status](https://img.shields.io/badge/Status-Resolvido-success)

## 📖 Descrição do Problema
O sistema de arquivos (ext4) monta a partição raiz (`/`) em modo somente leitura (`ro`) repentinamente. O sistema impede a criação de arquivos, download de pacotes e, em casos extremos, trava a interface gráfica.

**Hardware Afetado:**
- **CPU:** AMD Ryzen 7 7735HS (também relatado em séries 6000)
- **iGPU:** Radeon 680M
- **SSD:** Samsung PM9B1 (MZAL4256HBJD) / NVMe Gen4

**Sintomas no Terminal:**
```bash
$ touch arquivo.txt
touch: não foi possível tocar 'arquivo.txt': Sistema de arquivos somente para leitura

$ dmesg | grep -iE "nvme|ext4|error"
[ 3.160031] EXT4-fs error (device nvme0n1p2): ext4_validate_inode_bitmap:104: comm systemd-journal: Corrupt inode bitmap
[ 3.165304] EXT4-fs (nvme0n1p2): Remounting filesystem read-only
```

(Em casos mais graves, o terminal pode exibir I/O Error, Device not ready e reiniciar o sistema).

### 🧠 Causa Raiz

Trata-se de um conflito de gerenciamento de energia entre o kernel do Linux e o firmware do SSD NVMe, muito comum em processadores AMD recentes. 
O kernel envia um comando para o SSD entrar em estado de baixa energia (APST / PCIe ASPM). O SSD "dorme" e não acorda a tempo (causando timeouts). Como medida de segurança para evitar corrupção massiva, o kernel do Linux remonta o sistema de arquivos como somente leitura. Se o sistema tentar gravar algo no exato momento do erro, a tabela de inodes se corrompe.

### 🚑 Solução de Emergência

Se você está [preso] no terminal (Recovery Mode) e não consegue gravar nada, é necessário reparar a corrupção do sistema de arquivos:

1. Acesse o prompt de recuperação como root.
2. Identifique o nome da sua partição raiz (geralmente nvme0n1p2).
3. Desmonte a partição (se possível) e force o reparo:
   ```bash
   fsck.ext4 -f -y /dev/nvme0n1p2
   ```
   (O parâmetro -f força a checagem e -y responde "sim" a todas as correções).
4. Reinicie o sistema:
   ```bash
   reboot
   ```

## 🛡️ Solução de Prevenção (GRUB e Kernel)

Para impedir que o SSD entre em modo de suspensão profunda e cause o erro novamente, adicione parâmetros de inicialização no GRUB para desativar o gerenciamento agressivo de energia:

1. Edite o arquivo do GRUB:
   ```bash
   sudo nano /etc/default/grub
   ```
2. Encontre a linha GRUB_CMDLINE_LINUX_DEFAULT e adicione os seguintes parâmetros:
   ```text
   GRUB_CMDLINE_LINUX_DEFAULT="quiet splash nvme_core.default_ps_max_latency_us=0 pcie_aspm=off"
   ```
   * nvme_core.default_ps_max_latency_us=0: Desativa os estados de baixa latência do SSD NVMe.
   * pcie_aspm=off: Desativa o Active State Power Management (ASPM) do PCIe.
3. Salve o arquivo e atualize o GRUB:
   ```bash
   sudo update-grub
   ```
4. Atualize o Kernel: Certifique-se de estar usando o kernel mais recente disponível para a sua distro (no Linux Mint, via Gerenciador de Atualizações > Kernels). Kernels 6.5+ possuem correções específicas para plataformas AMD.

### 🔄 Solução Definitiva (Firmware do SSD)

Em alguns modelos (como o Samsung PM9B1), as configurações do GRUB não são suficientes. O SSD continua perdendo a conexão sob carga pesada (causando I/O Error e reinicializações). A solução definitiva é atualizar o firmware:

1. Instale o fwupdmgr (se não estiver instalado) e verifique se há atualizações para o SSD:
   ```bash
   sudo fwupdmgr get-updates
   ```
2. Se houver uma atualização de firmware disponível, instale-a:
   ```bash
   sudo fwupdmgr update
   ```
3. Reinicie o computador e não interrompa o processo (o firmware será gravado no hardware durante a inicialização).

## ✅ Como testar se resolveu

Após reiniciar, abra o terminal e tente criar um arquivo de teste:

```bash
touch /teste.txt
```

Se não aparecer a mensagem de erro, o sistema voltou ao normal. Para monitorar se o SSD ainda desconecta, rode:

```bash
sudo dmesg -w | grep -iE "nvme|I/O"
```

Se o terminal ficar vazio durante o uso pesado, o problema foi 100% resolvido.

---

## 🌡️ Fator Térmico e Kernel Panic (Atualização)

Após o firmware e os ajustes do GRUB, o sistema ainda apresentou Kernel Panic durante jogos pesados, caindo no prompt `(initramfs)`.
O problema foi isolado como **superaquecimento do SSD NVMe** ou design térmico deficiente do notebook. Ao utilizar refrigeração externa, a estabilidade foi restaurada, sugerindo que o controlador do SSD perde a conexão PCIe ao atingir altas temperaturas.

**Recomendação:** Em notebooks finos com Ryzen 7000, monitore a temperatura do SSD (`smartctl -A /dev/nvme0n1`) sob carga. Se passar de 75°C, considere usar bases refrigeradas ou acionar a garantia por falha de projeto térmico.

---

## ⚠️ Boas Práticas

* ❌ Evite usar "Suspender": Até que o bug seja 100% corrigido no kernel, desligue o notebook em vez de suspendê-lo.
* ❌ Evite desligamentos forçados: Segurar o botão de power gera o "dirty bit", o que agrava a corrupção do disco.
* 🔄 Atualize a BIOS: Fabricantes (Lenovo, Acer, Asus) lançaram atualizações de microcódigo (AGESA) que melhoram a estabilidade de energia.

---

## 📚 Referências

* Arch Wiki - NVMe Power Management
* Kernel Bugzilla - AMD Ryzen 7000 NVMe Timeouts
* Discussões da comunidade Linux Mint sobre o hardware

---

> Documentado por Ainysecs em 03/12/2026.