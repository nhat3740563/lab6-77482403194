# Bao cao Lab 6 - mul16 tu RTL den GDSII

Ho ten: Nguyen Ngoc Thien Nhat  MSSV: 77482403194

## Buoc 1 - Tong hop nhanh bang Yosys

- Thong bao loi/canh bao cua Yosys truoc khi sua: ERROR: Latch inferred for signal `\mul16.\tong' from always_comb process; Verilator: %Warning-LATCH rtl/mul16.sv:50 Latch inferred for signal 'mul16.tong'
- Dong RTL sai va cach sua: dong 51 trong always_comb: if (mplier[0]) tong = acc + mcand; khi mplier[0]=0 tong khong duoc gan nen phai nho gia tri cu -> 32 latch. Sua: tong = acc + mcand; (luon gan), viec chon cong hay khong da nam o if (mplier[0]) acc <= tong; trong always_ff
- Vi sao smoke test va tb_mul16 van PASS voi ban loi: tong chi duoc dung trong if (mplier[0]) acc <= tong; dung luc no vua duoc gan, gia tri cu cua latch khong bao gio duoc doc; testbench chi kiem chuc nang, khong thay phan cung thua
- Sau khi sua - tong so cell (Number of cells): 364
- Sau khi sua - so flip-flop ($_DFF_...) / so latch ($_DLATCH_...): 87 flip-flop (30 $_DFFE_PP_ + 3 $_DFF_P_ + 2 $_SDFFCE_PN0P_ + 52 $_SDFFE_PP0P_) / 0 latch. Tinh tay 86 (acc 32 + mcand 32 + mplier 16 + cnt 4 + state 2); Yosys ma hoa lai FSM thanh one-hot 3 bit nen them 1

## Buoc 3 - Chay flow

- Ten thu muc run: runs/RUN_2026-12-19_09-00-48
- Thoi gian chay (phut): khoang 1.3 (09:00:48 -> 09:02:08), 74 buoc
- Flow ket thuc voi dong nao: Flow complete. (truoc do: Check for Magic Illegal Overlap errors clear. / Check for LVS errors clear.)

## Buoc 4 - Tong hop va timing (CLOCK_PERIOD = 20 ns)

| Chi so | Gia tri |
|---|---|
| So cell (instance count) | 735 |
| Dien tich cell (um^2) | 5793.06 |
| Dien tich die (um^2) | 14202.6 |
| Setup worst slack (ns) | 13.283 (goc max_ss_100C_1v60) |
| Hold worst slack (ns) | 0.1033 (goc min_ff_n40C_1v95) |
| So vi pham setup / hold | 0 / 0 |

Thu chu ky ngan (CLOCK_PERIOD = .... ns):

| Chi so | Gia tri |
|---|---|
| Setup worst slack (ns) | |
| So vi pham setup | |
| Goc PVT xau nhat (setup) | |

- Tan so toi da uoc luong (MHz): ~149 (chu ky nho nhat = 20 - 13.283 = 6.717 ns; 1000 / 6.717)

## Buoc 5 - Layout

- Kich thuoc die (um x um): 113.935 x 124.655 (DIEAREA (0 0) (113935 124655), don vi 1/1000 um) = 14202.6 um^2, khop die__area buoc 4
- Mo ta ngan: cell dat o dau, duong nguon, cay clock: chan I/O nam doc bien die (met2 o canh tren/duoi, met3 o canh trai/phai); 37 hang cell chuan cung chieu cao xep ngang; nguon VPWR/VGND chay ngang theo moi hang tren met1, 2 dai nguon lon met4 chay doc, met5 trong vi die (114x125 um) nho hon khoang cach dai nguon 153 um; huong day: met1 ngang, met2 doc, met3 ngang, met4 doc (xen ke, noi nhau bang via); cay clock: 9 clock buffer + 7 clock inverter

## Buoc 6 - DRC va LVS

- So loi DRC Magic: 0 (magic__drc_error__count); router cung 0 sau 5 vong (116 -> 40 -> 59 -> 1 -> 0)
- So loi DRC KLayout: 0 (klayout__drc_error__count)
- Dong ket luan cua Netgen LVS: Circuits match uniquely. (layout va netlist deu 607 devices, 637 nets)
- So vi pham antenna: 0 net, 0 pin (khong can diode antenna)
