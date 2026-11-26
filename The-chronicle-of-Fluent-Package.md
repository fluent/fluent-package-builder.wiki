# Support Lifecycle

* [Fluent Package (LTS)](#fluent-package-lts)
  * v5 (LTS) EOL: Dec, 2025 💣
  * v6 (LTS) scheduled EOL: Dec, 2027 
* [Fluent Package](#fluent-package-normal-release)
  * v5 scheduled EOL: Aug, 2025 💣

```mermaid
gantt
    title Fluent Package Support Lifecycle
    dateFormat  YYYY-MM-DD
    axisFormat  %Y-%m

    section v5.0.x (LTS)
    Full Support        :done, v5-full, 2023-08-29, 2025-08-29
    Maintenance Support :done  v5-main, 2025-08-30, 2025-12-31
    End of Support      :milestone, v5-eol, 2025-12-31, 0d

    section v6.0.x (LTS)
    Full Support        :active, v60x-full, 2025-08-29, 2027-08-29
    Maintenance Support :        v60x-main, 2027-08-30, 2027-12-31
    End of Support      :milestone, v51-eol, 2027-12-31, 0d
```


# History of bundled fluentd version

## Fluent Package v6 (LTS)

* [6.0.6: 2026-11-24](https://www.fluentd.org/blog/fluent-package-v6.0.6-has-been-released)
* [6.0.5: 2026-09-29](https://www.fluentd.org/blog/fluent-package-v6.0.5-has-been-released)
* [6.0.4: 2026-06-26](https://www.fluentd.org/blog/fluent-package-v6.0.4-has-been-released)
* [6.0.3: 2026-03-27](https://www.fluentd.org/blog/fluent-package-v6.0.3-has-been-released)
* [6.0.2: 2026-02-27](https://www.fluentd.org/blog/fluent-package-v6.0.2-has-been-released)
* [6.0.1: 2025-11-11](https://www.fluentd.org/blog/fluent-package-v6.0.1-has-been-released)
* [6.0.0: 2025-08-29](https://www.fluentd.org/blog/fluent-package-v6.0.0-has-been-released)

### RHEL 10 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.0.6|fluentd-1.19.4|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.0.5|fluentd-1.19.4|ruby 3.4.11 (2026-09-23 revision 592f1ffdb3) +PRISM [x86_64-linux]|
|6.0.4|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.3|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.2|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x86_64-linux]|
|6.0.1|fluentd-1.19.1|ruby 3.4.7 (2025-10-08 revision 7a5688e2a2) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### RHEL 9 2023 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.0.6|fluentd-1.19.4|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.0.5|fluentd-1.19.4|ruby 3.4.11 (2026-09-23 revision 592f1ffdb3) +PRISM [x86_64-linux]|
|6.0.4|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.3|fluentd-1.19.2|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.2|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x86_64-linux]|
|6.0.1|fluentd-1.19.1|ruby 3.4.7 (2025-10-08 revision 7a5688e2a2) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### RHEL 8 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.0.6|fluentd-1.19.4|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.0.5|fluentd-1.19.4|ruby 3.4.11 (2026-09-23 revision 592f1ffdb3) +PRISM [x86_64-linux]|
|6.0.4|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.2|fluentd-1.19.2|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.2|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x86_64-linux]|
|6.0.1|fluentd-1.19.1|ruby 3.4.7 (2025-10-08 revision 7a5688e2a2) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### AmazonLinux 2023 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.0.6|fluentd-1.19.4|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.0.5|fluentd-1.19.4|ruby 3.4.11 (2026-09-23 revision 592f1ffdb3) +PRISM [x86_64-linux]|
|6.0.4|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.3|fluentd-1.19.2|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x86_64-linux]|
|6.0.2|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x86_64-linux]|
|6.0.1|fluentd-1.19.1|ruby 3.4.7 (2025-10-08 revision 7a5688e2a2) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### Windows (x64)

|Fluent-Package|Fluentd|Ruby|Note|
|---|---|---|---|
|6.0.6|fluentd-1.19.4|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x64-mingw-ucrt]|
|6.0.5|fluentd-1.19.4|ruby 3.4.11 (2026-03-11 revision 592f1ffdb3) +PRISM [x64-mingw-ucrt]|
|6.0.4|fluentd-1.19.3|ruby 3.4.9 (2026-03-11 revision 76cca827ab) +PRISM [x64-mingw-ucrt]|
|6.0.3|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x64-mingw-ucrt]|Out of sync with 3.4.9|
|6.0.2|fluentd-1.19.2|ruby 3.4.8 (2025-12-17 revision 995b59f666) +PRISM [x64-mingw-ucrt]|
|6.0.1|fluentd-1.19.1|ruby 3.4.7 (2025-10-08 revision 7a5688e2a2) +PRISM [x64-mingw-ucrt]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x64-mingw-ucrt]|

## Fluent Package v6 (Normal Release)

* [6.1.1: 2026-11-26](https://www.fluentd.org/blog/fluent-package-v6.1.1-has-been-released)
* [6.1.0: 2026-10-29](https://www.fluentd.org/blog/fluent-package-v6.1.0-has-been-released)
* [6.0.0: 2025-08-29](https://www.fluentd.org/blog/fluent-package-v6.0.0-has-been-released)

### RHEL 10 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.1.1|fluentd-1.20.1|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.1.0|fluentd-1.20.1|ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### RHEL 9 2023 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.1.1|fluentd-1.20.1|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.1.0|fluentd-1.20.1|ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### RHEL 8 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.1.1|fluentd-1.20.1|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.1.0|fluentd-1.20.1|ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### AmazonLinux 2023 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.1.1|fluentd-1.20.1|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x86_64-linux]|
|6.1.0|fluentd-1.20.1|ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x86_64-linux]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x86_64-linux]|

### Windows (x64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|6.1.1|fluentd-1.20.1|ruby 3.4.13 (2026-11-19 revision 48857d6f2e) +PRISM [x64-mingw-ucrt]|
|6.1.0|fluentd-1.20.1|ruby 3.4.12 (2026-10-23 revision 366f5fdc00) +PRISM [x64-mingw-ucrt]|
|6.0.0|fluentd-1.19.0|ruby 3.4.5 (2025-07-16 revision 20cda200d3) +PRISM [x64-mingw-ucrt]|

## Fluent Package v5 (LTS)

* [5.0.9: 2025-12-19](https://www.fluentd.org/blog/fluent-package-v5.0.9-has-been-released)
* [5.0.8: 2025-10-08](https://www.fluentd.org/blog/fluent-package-v5.0.8-has-been-released)
* [5.0.7: 2025-05-16](https://www.fluentd.org/blog/fluent-package-v5.0.7-has-been-released)
* [5.0.6: 2025-02-14](https://www.fluentd.org/blog/fluent-package-v5.0.6-has-been-released)
* [5.0.5: 2024-11-08](https://www.fluentd.org/blog/fluent-package-v5.0.5-has-been-released)
* [5.0.4: 2024-06-29](https://www.fluentd.org/blog/fluent-package-v5.0.4-has-been-released)
* [5.0.3: 2024-03-29](https://www.fluentd.org/blog/fluent-package-v5.0.3-has-been-released)
* [5.0.2: 2023-11-29](https://www.fluentd.org/blog/fluent-package-v5.0.2-has-been-released)
* 5.0.1: 2023-08-29 No Blog entry
* 5.0.0: 2023-07-28 No Blog entry

### Windows (x64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.0.9|fluentd-1.16.11|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x64-mingw-ucrt]|
|5.0.8|fluentd-1.16.10|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x64-mingw-ucrt]|
|5.0.7|fluentd-1.16.9|ruby 3.2.8 (2025-03-26 revision 13f495dc2c) [x64-mingw-ucrt]|
|5.0.6|fluentd-1.16.7|ruby 3.2.7 (2025-02-04 revision 02ec315244) [x64-mingw-ucrt]|
|5.0.5|fluentd-1.16.6|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x64-mingw-ucrt]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x64-mingw-ucrt]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x64-mingw-ucrt]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|

### RHEL 9 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.0.9|fluentd-1.16.11|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x86_64-linux]|
|5.0.8|fluentd-1.16.10|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x86_64-linux]|
|5.0.7|fluentd-1.16.9|ruby 3.2.8 (2025-03-26 revision 13f495dc2c) [x86_64-linux]|
|5.0.6|fluentd-1.16.7|ruby 3.2.7 (2025-02-04 revision 02ec315244) [x86_64-linux]|
|5.0.5|fluentd-1.16.6|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x86_64-linux]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x86_64-linux]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|

### RHEL 8 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.0.9|fluentd-1.16.11|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x86_64-linux]|
|5.0.8|fluentd-1.16.10|ruby 3.2.9 (2025-07-24 revision 8f611e0c46) [x86_64-linux]|
|5.0.7|fluentd-1.16.9|ruby 3.2.8 (2025-03-26 revision 13f495dc2c) [x86_64-linux]|
|5.0.6|fluentd-1.16.7|ruby 3.2.7 (2025-02-04 revision 02ec315244) [x86_64-linux]|
|5.0.5|fluentd-1.16.6|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x86_64-linux]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x86_64-linux]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|

### RHEL 7 (x86_64/aarch64)

No support since 5.0.4.

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|

## Fluent Package (Normal release)

Since 5.1.0, the content of package was different from Fluent Package (LTS)

* [5.2.0: 2024-12-14](https://www.fluentd.org/blog/fluent-package-v5.2.0-has-been-released)
* [5.1.0: 2024-07-29](https://www.fluentd.org/blog/fluent-package-v5.1.0-has-been-released)

### Windows

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.2.0|fluentd-1.18.0|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x64-mingw-ucrt]|
|5.1.0|fluentd-1.17.0|ruby 3.2.5 (2024-07-26 revision 31d0f1a2e7) [x64-mingw-ucrt]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x64-mingw-ucrt]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x64-mingw-ucrt]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x64-mingw-ucrt]|

### RHEL 9 (x86_64/aarch64)


|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.2.0|fluentd-1.18.0|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x86_64-linux]|
|5.1.0|fluentd-1.17.0|ruby 3.2.5 (2024-07-26 revision 31d0f1a2e7) [x86_64-linux]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x86_64-linux]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|

### RHEL 8 (x86_64/aarch64)

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.2.0|fluentd-1.18.0|ruby 3.2.6 (2024-10-30 revision 63aeb018eb) [x86_64-linux]|
|5.1.0|fluentd-1.17.0|ruby 3.2.5 (2024-07-26 revision 31d0f1a2e7) [x86_64-linux]|
|5.0.4|fluentd-1.16.5|ruby 3.2.4 (2024-04-23 revision af471c0e01) [x86_64-linux]|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|

### RHEL 7 (x86_64/aarch64)

No support since 5.0.4

|Fluent-Package|Fluentd|Ruby|
|---|---|---|
|5.0.3|fluentd-1.16.5|ruby 3.2.3 (2024-01-18 revision 52bb2ac0a6) [x86_64-linux]|
|5.0.2|fluentd-1.16.3|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.1|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
|5.0.0|fluentd-1.16.2|ruby 3.2.2 (2023-03-30 revision e51014f9c0) [x86_64-linux]|
