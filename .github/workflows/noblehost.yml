name: Noblehost Renew
on:
  schedule:
    - cron: "22 13 * * *"
  workflow_dispatch:

jobs:
  renew:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout private repo
        uses: actions/checkout@v4
        with:
          repository: seav/noblehost
          token: ${{ secrets.REPO_PAT }}
          ref: main

      - uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - run: |
          sudo apt-get update && sudo apt-get install -y xvfb
          pip install seleniumbase pyautogui

      - uses: alphaxcv/warp@1.0

      - run: python renew.py
        env:
          PYTHONUNBUFFERED: "1"
          NH_USER: ${{ secrets.NH_USER }}
          NH_PASS: ${{ secrets.NH_PASS }}

      - uses: actions/upload-artifact@v4
        if: failure()
        with:
          name: shots
          path: shots/
          if-no-files-found: warn
