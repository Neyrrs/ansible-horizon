# Setup collection Ansible

Gunakan `ansible-core` 2.17 atau lebih baru. Dari root proyek, jalankan:

```sh
ansible-galaxy collection install -r collections/requirements.yml -p collections
```

Tarball disimpan di `vendor/` pada root proyek agar instalasi bisa berjalan offline.

Perintah ini bisa diulang untuk memasang collection yang belum ada. Ansible
Galaxy akan mengisi `collections/ansible_collections/`, yang sudah tercantum
di `ansible.cfg`. Untuk memasang ulang versi yang dipin, tambahkan `--force`.

Library Python `proxmoxer` (2.3.0 atau lebih baru), `requests`, dan `pywinrm`
tetap diperlukan pada controller. Pasang lewat pengelola paket OS untuk Python
yang dipakai Ansible. Setup ini bisa dijalankan tanpa venv atau execution
environment.
