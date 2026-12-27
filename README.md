# ScamDNA

Paste a WhatsApp message or SMS. ScamDNA answers **Stop**, **Check first** or **Cannot verify**, and highlights the exact words that explain why. It never says "safe".

The whole site is one file, `public/index.html`. It works offline, and the message you paste is not sent anywhere.

## How it decides

- Simple rules decide the answer.
- A small local model runs beside them for testing only. It never changes the answer.

## Test result

On 92 public reports about banks, SIMs and bills, reviewed once:

| | Scams caught | Genuine wrongly flagged |
|---|---|---|
| Rules | 69 of 74 | 1 of 18 |
| Local model | 71 of 74 | 11 of 18 |

This is a small test, not real-world accuracy. It has no internship messages.

## Credits

- Test messages: Agarwal, Papasavva, Suarez-Tangil and Vasek, "Fishing for Smishing", ACM IMC 2025, [CC BY 4.0](https://github.com/reportsmishing/Smishing-Dataset-IMC25)
- Model: [scam-sms-classifier-mini](https://huggingface.co/sumankrsh/scam-sms-classifier-mini) by Suman Mukherjee, Apache-2.0
- Font: Schibsted Grotesk, SIL Open Font License
