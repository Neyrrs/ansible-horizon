# Omnissa Automate

Playbook Ansible ini membuat VM Windows untuk VDI di Proxmox dan memasukkannya
ke Active Directory. Playbook meminta jumlah VM, lalu memproses beberapa VM sekaligus (default 5).
Proses clone template dijalankan satu per satu untuk menghindari lock Proxmox;
setelah clone selesai, tiap VM lanjut dinyalakan, menunggu IPv4 dari DHCP melalui
QEMU Guest Agent, mengganti hostname Windows menjadi nama unik yang pendek,
lalu DNS diatur dan domain join dijalankan lewat WinRM secara paralel.
Ringkasan di akhir menampilkan status setiap VM.
Lihat [FLOW.md](FLOW.md) untuk alur provisioning.

## 1. Siapkan controller

Controller adalah mesin tempat `ansible-playbook` dijalankan. Siapkan Python 3.10
atau lebih baru, `ansible-core` minimal 2.17, dan library Python
`proxmoxer>=2.3`, `requests`, serta `pywinrm`. Semua library harus tersedia di
Python yang digunakan Ansible.

Jika paket tersebut tersedia di pengelola paket OS, gunakan paket OS. Jika perlu
memasang lewat pip, contoh berikut menyimpan paket di direktori pengguna tanpa
venv atau perubahan pada Python sistem. Jalankan dua perintah `export` lagi saat
membuka shell baru untuk menjalankan proyek.

```sh
python3 -m pip install --target "$HOME/.local/share/omnissa-ansible" \
  'ansible-core>=2.17' 'proxmoxer>=2.3' requests pywinrm
export PYTHONPATH="$HOME/.local/share/omnissa-ansible${PYTHONPATH:+:$PYTHONPATH}"
export PATH="$HOME/.local/share/omnissa-ansible/bin:$PATH"
ansible --version
```

## 2. Install collection

Dari root repo, jalankan perintah berikut. Ketiga collection
(`community.proxmox`, `microsoft.ad`, dan `ansible.windows`) dipasang offline dari
tarball di [vendor/](vendor/). Hasil ekstraksi masuk ke
`collections/ansible_collections/` dan diabaikan oleh Git.

```sh
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

## 3. Sesuaikan Proxmox, Windows, dan Active Directory

- Di [vars/vars.yml](vars/vars.yml), sesuaikan alamat API Proxmox, akun API,
  node, storage, dan nama template Windows. Akun API perlu izin untuk clone,
  menyalakan VM, dan membaca status serta informasi jaringan guest. Atur
  `proxmox_parallelism` untuk menentukan jumlah maksimum VM yang diproses
  bersamaan; sesuaikan juga `forks` di `ansible.cfg` jika ingin menaikkan batas
  di atas 5.
- Atur `ad_dns_server`, `ad_domain`, dan `ad_ou` sesuai lingkungan. Nilai bisa
  ditambahkan ke `vars/vars.yml` untuk menggantikan default role.
- Siapkan template Windows dengan QEMU Guest Agent aktif di Windows dan
  di konfigurasi VM Proxmox. Aktifkan DHCP pada adaptor jaringan Windows agar
  setiap VM hasil clone mendapat IPv4 otomatis. Controller perlu akses ke API
  Proxmox dan WinRM pada VM (HTTP port
  5985 dengan NTLM). VM perlu akses ke DNS dan domain controller.
- Playbook mengecek IPv4 segera setelah VM menyala dan mencoba lagi hingga 60
  kali dengan jeda 5 detik. Atur `proxmox_dhcp_retries` dan
  `proxmox_dhcp_retry_delay` di `vars/vars.yml` bila perlu.

## 4. Siapkan kredensial dengan Ansible Vault

Lihat [vars/vault.example.yml](vars/vault.example.yml) untuk nama variabel.
Vault perlu berisi password akun API Proxmox, akun admin lokal Windows untuk
WinRM, dan akun Active Directory yang berhak join komputer ke OU tujuan.

Untuk mengubah vault yang sudah ada, gunakan password vault saat ini.

```sh
ansible-vault edit vars/vault.yml
```

Jika `vars/vault.yml` belum ada, buat dengan `ansible-vault create vars/vault.yml`,
lalu isi variabel sesuai contoh. Simpan kredensial hanya di file terenkripsi.

## 5. Jalankan playbook

Dari root repo, periksa sintaks, lalu jalankan playbook. `-i localhost,` memakai
controller sebagai target awal. Biarkan koma setelah `localhost`.

```sh
ansible-playbook -i localhost, playbook.yml --syntax-check --ask-vault-pass
ansible-playbook -i localhost, playbook.yml --ask-vault-pass
```

Masukkan password vault dan jumlah VM saat diminta. Untuk langsung menentukan
jumlah VM, tambahkan `-e survey_vdi_count=2` pada perintah kedua. Setiap run
membuat batch baru. Cek ringkasan VM dan status domain join sebelum menjalankan
ulang batch yang gagal karena VM yang sudah berhasil dibuat tetap ada.

## 6. Daftarkan VDI ke Horizon Connection Server

Registrasi berjalan setelah VDI berhasil join AD. Sesuaikan nama server dan
path installer di dalam template Windows lewat `vars/vars.yml`.

```yaml
horizon_connection_server: horizon.example.local
horizon_agent_installer_path: 'C:\Installers\Horizon-Agent.exe'
```

Isi `horizon_registration_user` di `vars/vault.yml` dengan format
`DOMAIN\akun-registrasi` atau `akun-registrasi@domain.local`. Gunakan YAML
single quotes agar backslash tidak diproses sebagai escape character. Simpan
`horizon_registration_password` di `vars/vault.yml`.
Role `join_horizon` menjalankan installer lokal di tiap VDI dalam mode unmanaged
melalui `ansible.windows`, yang sudah tersedia di requirements collection.
Siapkan template dengan file installer dan Windows yang belum terdaftar ke Horizon.

Ringkasan `registration_submitted` berarti installer selesai. Cek VDI di
**Settings → Registered Machines → Others** pada Horizon Console sebelum
menambahkannya ke manual desktop pool.
[Dokumentasi Omnissa](https://docs.omnissa.com/Desktops-and-Applications-in-Horizon-V2606/InstallHorizonAgentonaNonvSphereMachine/)
