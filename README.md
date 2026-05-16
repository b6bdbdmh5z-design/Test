name: Sync VPN config to Yandex Disk

on:
  schedule:
    - cron: '*/15 * * * *'
  workflow_dispatch:

jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - name: Download from GitHub
        run: |
          curl -L -o vpn_config.txt "https://raw.githubusercontent.com/igareck/vpn-configs-for-russia/main/Vless-Reality-White-Lists-Rus-Mobile.txt"
          
      - name: Upload to Yandex Disk
        run: |
          curl -X PUT \
            -H "Authorization: OAuth ${{ secrets.YA_TOKEN }}" \
            --upload-file vpn_config.txt \
            "https://cloud-api.yandex.net/v1/disk/resources/upload?path=/vpn_config.txt&overwrite=true"
