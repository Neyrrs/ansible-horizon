# Flow provisioning saat ini

1. User isi jumlah VM.
2. Proxmox clone template dan menyalakan VM.
3. Windows mendapat IP. QEMU Guest Agent melaporkan IP itu ke Ansible.
4. Ansible menunggu WinRM siap, lalu mengatur DNS Active Directory di Windows.
5. Windows join domain. Playbook menampilkan hasil tiap VM.

## Kendala

1. VM harus mendapat IP dulu supaya Ansible bisa masuk lewat WinRM dan Windows bisa menghubungi domain controller. IP guest berasal dari DHCP atau konfigurasi statis di Windows. Kalau VM belum mendapat IP sampai batas waktu, join domain untuk VM itu gagal.
