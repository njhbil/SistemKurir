# Sistem Kurir

A console program in C++ for managing package deliveries (*Sistem Pengelolaan Paket*). An admin registers packages and couriers and assigns packages to couriers; couriers log in to update delivery status. All data is kept in linked lists in memory. The program's menus and messages are in Indonesian.

## Features

### Admin
- Add a package: sender, recipient, origin and destination address, weight, and service type (Ekonomi, Reguler, Express)
- Automatic tracking number (*nomor resi*) built from the addresses, weight, and service type, with a check that each number is unique
- View packages one by one with Next / Previous navigation
- Edit package data, change package status, delete a package
- Add couriers: the program generates a courier ID from the location and name
- Assign packages to a courier (*Temukan Kurir*): Express packages are listed first, then Reguler, then Ekonomi. A package goes to a courier whose location matches the package's destination address; a courier can carry fewer than 5 packages and up to 20 kg in total
- Verify deliveries that couriers marked as done (*Verifikasi Paket*)
- Handle failed deliveries (*Daftar Paket Gagal*): reassign to another courier or mark the package as failed, with a delivery attempt counter
- Delivery statistics: delivered packages, failed packages, available couriers
- Delivery history (*Riwayat Pengiriman*) of verified packages

### Courier
- Log in with courier ID and password
- See the list of packages to deliver
- Update a package to *Selesai* (done, waits for admin verification) or *Gagal Dikirim* (failed)

## Data structures

- Circular doubly linked list for packages (`TNode`)
- Singly linked lists for couriers, tracking numbers, packages waiting for verification, failed packages, and delivery history

No data is saved to a file, so everything is lost when the program exits.

## Requirements

- A C++ compiler with C++11 support or newer (for example g++ or MinGW)

## Build and run

There is no Makefile; compile the single source file directly:

```bash
git clone https://github.com/njhbil/SistemKurir.git
cd SistemKurir
g++ -o sistemkurir SISTEMKURIR.cpp
./sistemkurir        # on Windows: sistemkurir.exe
```

## Usage

1. Choose **1. Login sebagai Admin** (no password needed) or **2. Login sebagai Kurir**.
2. As admin, add couriers first (menu 6), then add packages (menu 1), and assign them with *Temukan Kurir* (menu 7).
3. Note the courier ID shown after adding a courier; the courier uses it with their password to log in.
4. As a courier, update package status. Done packages then appear in the admin's *Verifikasi Paket* menu.
