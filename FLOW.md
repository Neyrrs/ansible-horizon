# Flow provisioning VDI

## Alur antrean

1. User mengisi jumlah VM yang ingin dibuat.
2. Playbook membuat antrean VM dan memilih rentang VMID yang tersedia di Proxmox.
3. Ansible memproses antrean satu per satu di `localhost` (tanpa host worker): clone template, menyalakan VM, dan memverifikasi statusnya.
4. Untuk setiap VM, Ansible menunggu QEMU Guest Agent melaporkan IPv4 Windows dari DHCP dan mengabaikan alamat loopback serta link-local.
5. Ansible mengatur DNS Active Directory di Windows lewat WinRM, mengganti hostname, lalu join domain.
6. Setelah join domain berhasil, Ansible menjalankan installer Horizon Agent yang sudah ada di template.
7. Setelah seluruh antrean selesai, playbook menampilkan hasil tiap VM.

## Penanganan kegagalan

Jika IPv4 belum tersedia setelah semua percobaan, hasil VM mencatat `guest_ip_unavailable`; antrean berlanjut ke VM berikutnya dan proses join domain untuk VM tersebut dilewati.
