# Flow provisioning saat ini

1. User isi jumlah VM.
2. Proxmox clone template dan menyalakan VM.
3. Ansible menunggu QEMU Guest Agent melaporkan IPv4 Windows dari DHCP dan mengabaikan alamat loopback serta link-local.
4. Ansible mengatur DNS Active Directory di Windows lewat WinRM.
5. Windows join domain.
6. Jika registrasi Horizon diaktifkan, Ansible menjalankan installer Horizon Agent yang sudah ada di template. Playbook menampilkan hasil tiap VM.

## Kendala

Jika IPv4 belum tersedia setelah semua percobaan, ringkasan mencatat `guest_ip_unavailable` dan playbook lanjut ke VM berikutnya. Join domain untuk VM tersebut dilewati.
