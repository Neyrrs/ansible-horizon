# Flow provisioning saat ini

1. User isi jumlah VM.
2. Ansible membuat satu worker untuk setiap VM dan menjalankan maksimal 5 worker sekaligus secara default.
3. Ansible membaca VMID yang sudah ada, menetapkan VMID berbeda untuk setiap worker, lalu mengkloning template satu per satu untuk menghindari lock pada template bersama.
4. Ansible menunggu QEMU Guest Agent melaporkan IPv4 Windows dari DHCP dan mengabaikan alamat loopback serta link-local.
5. Ansible mengatur DNS Active Directory di Windows lewat WinRM.
6. Windows join domain.
7. Setelah join domain berhasil, Ansible menjalankan installer Horizon Agent yang sudah ada di template. Setelah semua worker selesai, playbook menampilkan hasil tiap VM.

Atur batas worker melalui `proxmox_parallelism` di `vars/vars.yml`. Nilai ini juga dibatasi oleh `forks` di `ansible.cfg`.

## Kendala

Jika IPv4 belum tersedia setelah semua percobaan, ringkasan mencatat `guest_ip_unavailable` dan playbook lanjut ke VM berikutnya. Join domain untuk VM tersebut dilewati.
