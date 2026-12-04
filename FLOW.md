# Flow provisioning saat ini

1. User isi jumlah VM.
<<<<<<< HEAD
2. Ansible membuat satu worker untuk setiap VM dan menjalankan maksimal 5 worker sekaligus secara default.
3. Ansible membaca VMID yang sudah ada, menetapkan VMID berbeda untuk setiap worker, lalu mengkloning template satu per satu untuk menghindari lock pada template bersama.
4. Nama VM Proxmox tetap memakai prefix `vdi`, timestamp, dan nomor urut. Untuk hostname Windows, tiap VM mendapat nama terpisah dengan format `V` + timestamp Unix UTC + nomor urut incremental, misalnya `V1796264635001`.
5. Ansible menunggu QEMU Guest Agent melaporkan IPv4 Windows dari DHCP dan mengabaikan alamat loopback serta link-local.
6. Sebelum domain join, Ansible mengubah hostname di dalam Windows menjadi nama unik tersebut dan me-reboot Windows bila diperlukan.
7. Ansible mengatur DNS Active Directory di Windows lewat WinRM, lalu Windows join domain.
8. Setelah join domain berhasil, Ansible menjalankan installer Horizon Agent yang sudah ada di template. Setelah semua worker selesai, playbook menampilkan hasil tiap VM.

Atur batas worker melalui `proxmox_parallelism` di `vars/vars.yml`. Nilai ini juga dibatasi oleh `forks` di `ansible.cfg`. Nama komputer Windows harus maksimal 15 karakter.
=======
2. Proxmox clone template, menyalakan VM, dan memberi VM serta hostname Windows nama yang sama.
3. Ansible menunggu QEMU Guest Agent melaporkan IPv4 Windows dari DHCP dan mengabaikan alamat loopback serta link-local.
4. Ansible mengatur DNS Active Directory di Windows lewat WinRM.
5. Windows join domain.
6. Setelah join domain berhasil, Ansible menjalankan installer Horizon Agent yang sudah ada di template. Playbook menampilkan hasil tiap VM.
>>>>>>> origin/staging

## Kendala

Jika IPv4 belum tersedia setelah semua percobaan, ringkasan mencatat `guest_ip_unavailable` dan playbook lanjut ke VM berikutnya. Join domain untuk VM tersebut dilewati.
