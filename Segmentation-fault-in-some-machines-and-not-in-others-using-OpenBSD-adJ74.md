In the context of [porting Avalanche tools to OpenBSD/adJ 7.4](https://github.com/vtamara/avalanchego/wiki/A-local-environment-in-OpenBSD-adJ-7.4-for-Avalanche) we experienced segmentation faults and traced them to `blst`.

We compiled and tested `blst` in different CPUS all of them running OpenBSD/adJ 7.4 wih `llvm 13.0.0` and  `go 1.22.0` we tested non-portable and portable builds as follows:

```
dmesg | grep cpu0
git clone git@github.com:supranational/blst
cd blst/bindings/go
go build
go test -v
go clean
go clean -cache
CGO_CFLAGS="-O2 -D__BLST_PORTABLE__" go build 
CGO_CFLAGS="-O2 -D__BLST_PORTABLE__" go test -v
cd ../../..
git clone -bv1.7.6adJ74 git@github.com:vtamara/avalanche-network-runner
cd avalanche-network-runner
./scripts/build.sh
./bin/avalanche-network-runner
```

The summary of results is:

| # | Processor | Non-portable running | Non-portable passing |  Portable running | Portable passing | ANR runs | 
|---|---|---|---|---|---|---|
| 1 | Intel(R) Core(TM) i7-4790 CPU @ 3.60GHz | 0 | 0 | 28 | 0 | No | 
| 2 | Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz | 28 | 28 | 28 | 0 | No |
| 3 | AMD Ryzen 5 4600G 3700.01 MHz | 28 | 28 | 28 | 28 | Yes |
| 4 | AMD FX(tm)-8350  4000.42 MHz | 0 | 0 | 28 |  0 | No |
| 5 | AMD Ryzen 5 2600 3400.01 MHz (g) | 28 | 28 | 28 | 28  | Yes |


# 1. Intel(R) Core(TM) i7-4790 CPU @ 3.60GHz (c)

## 1.1 dmesg output

```
cpu0 at mainbus0: apid 0 (boot processor)
cpu0: Intel(R) Core(TM) i7-4790 CPU @ 3.60GHz, 3791.30 MHz, 06-3c-03, patch 00000012
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,SMX,EST,TM2,SSSE3,SDBG,FMA3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,MOVBE,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,PAGE1GB,RDTSCP,LONG,LAHF,ABM,PERF,ITSC,FSGSBASE,TSC_ADJUST,BMI1,HLE,AVX2,SMEP,BMI2,ERMS,INVPCID,RTM,SENSOR,ARAT,XSAVEOPT,MELTDOWN
cpu0: 32KB 64b/line 8-way D-cache, 32KB 64b/line 8-way I-cache, 256KB 64b/line 8-way L2 cache, 8MB 64b/line 16-way L3 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 99MHz
cpu0: mwait min=64, max=64, C-substates=0.2.1.2.4, IBE
acpicpu0 at acpi0: C2(500@67 mwait.1@0x10), C1(1000@1 mwait.1), PSS
cpu0: using Broadwell MDS workaround
cpu0: Enhanced SpeedStep 3791 MHz: speeds: 3601, 3600, 3400, 3200, 3000, 2800, 2600, 2400, 2200, 2000, 1800, 1600, 1400, 1200, 1000, 800 MHz
```

## 1.2 Non-portable test

```
Caught SIGILL in blst_cgo_init, consult <blst>/bindings/go/README.md.
exit status 132
FAIL	github.com/supranational/blst/bindings/go	0.003s
```

## 1.3 Portable test

```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestEmptySignatureMinPk
=== CONT  TestSignVerifyAggregateMinSig
=== CONT  TestSignVerifyAugMinPk
SIGSEGV: segmentation violation
PC=0x4e19e9 m=4 sigcode=2 addr=0x4e2a80
signal arrived during cgo execution

goroutine 28 gp=0xc00014a380 m=4 mp=0xc00004d808 [syscall]:
runtime.cgocall(0x4bcf50, 0xc000141c60)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000141c38 sp=0xc000141c00 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc00019c020, 0xc00019c000, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc000141c60 sp=0xc000141c38 pc=0x4ac4a5
github.com/supranational/blst/bindings/go.KeyGen({0xc00019c000, 0x20, 0x0?}, {0x0, 0x0, 0x18?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:233 +0x88 fp=0xc000141ca0 sp=0xc000141c60 pc=0x4af8c8
github.com/supranational/blst/bindings/go.genRandomKeyMinSig()
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:481 +0x52 fp=0xc000141ce8 sp=0xc000141ca0 pc=0x4a7cd2
github.com/supranational/blst/bindings/go.generateBatchTestDataUncompressedMinSig(0x1)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:518 +0x22a fp=0xc000141e20 sp=0xc000141ce8 pc=0x4a862a
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinSig(0xc0001469c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:204 +0x54 fp=0xc000141f70 sp=0xc000141e20 pc=0x4a3034
testing.tRunner(0xc0001469c0, 0x24f050)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000141fc0 sp=0xc000141f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000141fe0 sp=0xc000141fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000141fe8 sp=0xc000141fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 1 gp=0xc0000061c0 m=nil [chan receive]:
runtime.gopark(0x3964b9ef?, 0xc00005b960?, 0x76?, 0x1c?, 0xc00005b978?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00005b928 sp=0xc00005b908 pc=0x3a056e
runtime.chanrecv(0xc00006e0e0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00005b9a0 sp=0xc00005b928 pc=0x36c5ff
runtime.chanrecv1(0xc0000242a0?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00005b9c8 sp=0xc00005b9a0 pc=0x36c232
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1650 +0x4ab fp=0xc00005bb60 sp=0xc00005b9c8 pc=0x43fceb
testing.tRunner(0xc00010e4e0, 0xc00005bc70)
	/usr/local/go/src/testing/testing.go:1695 +0x134 fp=0xc00005bbb0 sp=0xc00005bb60 pc=0x43f7b4
testing.runTests(0xc0000120d8, {0x50cce0, 0x1c, 0x1c}, {0x1?, 0x42934e?, 0x510920?})
	/usr/local/go/src/testing/testing.go:2159 +0x445 fp=0xc00005bca0 sp=0xc00005bbb0 pc=0x442625
testing.(*M).Run(0xc00010a0a0)
	/usr/local/go/src/testing/testing.go:2027 +0x68b fp=0xc00005bed0 sp=0xc00005bca0 pc=0x44102b
main.main()
	_testmain.go:133 +0x16c fp=0xc00005bf50 sp=0xc00005bed0 pc=0x4bc92c
runtime.main()
	/usr/local/go/src/runtime/proc.go:271 +0x28b fp=0xc00005bfe0 sp=0xc00005bf50 pc=0x3a012b
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005bfe8 sp=0xc00005bfe0 pc=0x3d4ba1

goroutine 2 gp=0xc000006c40 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000046fa8 sp=0xc000046f88 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc000046fe0 sp=0xc000046fa8 pc=0x3a03e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000046fe8 sp=0xc000046fe0 pc=0x3d4ba1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007180 m=nil [GC sweep wait]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000047780 sp=0xc000047760 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc00006e000)
	/usr/local/go/src/runtime/mgcsweep.go:278 +0x94 fp=0xc0000477c8 sp=0xc000047780 pc=0x38b3b4
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc0000477e0 sp=0xc0000477c8 pc=0x37fde5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000477e8 sp=0xc0000477e0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007340 m=nil [GC scavenge wait]:
runtime.gopark(0xc00006e000?, 0x27b188?, 0x1?, 0x0?, 0xc000007340?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000047f78 sp=0xc000047f58 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x510a40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc000047fa8 sp=0xc000047f78 pc=0x388dc9
runtime.bgscavenge(0xc00006e000)
	/usr/local/go/src/runtime/mgcscavenge.go:653 +0x3c fp=0xc000047fc8 sp=0xc000047fa8 pc=0x38933c
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc000047fe0 sp=0xc000047fc8 pc=0x37fd85
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000047fe8 sp=0xc000047fe0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 5 gp=0xc000007c00 m=nil [finalizer wait]:
runtime.gopark(0xc000046648?, 0x373b05?, 0xa8?, 0x1?, 0xc0000061c0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000046620 sp=0xc000046600 pc=0x3a056e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc0000467e0 sp=0xc000046620 pc=0x37ee27
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000467e8 sp=0xc0000467e0 pc=0x3d4ba1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc000007dc0 m=0 mp=0x5113c0 [syscall]:
runtime.cgocall(0x4bce90, 0xc00005cde0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc00005cdb8 sp=0xc00005cd80 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_hash_to_g1(0xc00017e090, 0x0, 0x0, 0xc000022140, 0x32, 0x0, 0x0)
	_cgo_gotypes.go:429 +0x45 fp=0xc00005cde0 sp=0xc00005cdb8 pc=0x4ac1a5
github.com/supranational/blst/bindings/go.HashToG1({0x5702a0, 0x0, 0x2410be?}, {0xc000022140, 0x32, 0xc00005ceb8?}, {0x0, 0x0, 0xc00005ce90?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:1934 +0xc5 fp=0xc00005ce30 sp=0xc00005cde0 pc=0x4b6ae5
github.com/supranational/blst/bindings/go.jsonG1HashToCurve(0xc00010e680, {0x24d7d2, 0x3d})
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:74 +0x3fb fp=0xc00005cf48 sp=0xc00005ce30 pc=0x49581b
github.com/supranational/blst/bindings/go.TestG1HashToCurve(0xc00010e680)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:87 +0x2e fp=0xc00005cf70 sp=0xc00005cf48 pc=0x495a4e
testing.tRunner(0xc00010e680, 0x24eff0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00005cfc0 sp=0xc00005cf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00005cfe0 sp=0xc00005cfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005cfe8 sp=0xc00005cfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 7 gp=0xc000130000 m=nil [runnable]:
runtime.gopark(0xc000108be8?, 0xc000070000?, 0x0?, 0x0?, 0xc00005de60?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00005de10 sp=0xc00005ddf0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00005de88 sp=0xc00005de10 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00005deb0 sp=0xc00005de88 pc=0x36c232
testing.(*T).Parallel(0xc00010e820)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00005df48 sp=0xc00005deb0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestG2HashToCurve(0xc00010e820)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:170 +0x18 fp=0xc00005df70 sp=0xc00005df48 pc=0x496678
testing.tRunner(0xc00010e820, 0x24eff8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00005dfc0 sp=0xc00005df70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00005dfe0 sp=0xc00005dfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005dfe8 sp=0xc00005dfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 8 gp=0xc0001301c0 m=nil [runnable]:
runtime.gopark(0xc000108cb8?, 0xc000070000?, 0x0?, 0x0?, 0xc000056e60?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000056e10 sp=0xc000056df0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000056e88 sp=0xc000056e10 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000056eb0 sp=0xc000056e88 pc=0x36c232
testing.(*T).Parallel(0xc00010e9c0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000056f48 sp=0xc000056eb0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestExpandMessageXmd(0xc00010e9c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:224 +0x18 fp=0xc000056f70 sp=0xc000056f48 pc=0x496cd8
testing.tRunner(0xc00010e9c0, 0x24efe8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000056fc0 sp=0xc000056f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000056fe0 sp=0xc000056fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000056fe8 sp=0xc000056fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 9 gp=0xc000130380 m=nil [runnable]:
runtime.gopark(0xc000108d88?, 0xc000070000?, 0x0?, 0x0?, 0xc000057b50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000057b00 sp=0xc000057ae0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000057b78 sp=0xc000057b00 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000057ba0 sp=0xc000057b78 pc=0x36c232
testing.(*T).Parallel(0xc00010eb60)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000057c38 sp=0xc000057ba0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMillerLoopN(0xc00010eb60)
	/home/vtamara/comp/go/blst/bindings/go/blst_miller_loop_test.go:9 +0x2a fp=0xc000057f70 sp=0xc000057c38 pc=0x496d4a
testing.tRunner(0xc00010eb60, 0x24f010)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000057fc0 sp=0xc000057f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000057fe0 sp=0xc000057fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000057fe8 sp=0xc000057fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 10 gp=0xc000130540 m=nil [runnable]:
runtime.gopark(0xc000108e58?, 0xc000070000?, 0x0?, 0x0?, 0xc000058e58?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000058e08 sp=0xc000058de8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000058e80 sp=0xc000058e08 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000058ea8 sp=0xc000058e80 pc=0x36c232
testing.(*T).Parallel(0xc00010ed00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000058f40 sp=0xc000058ea8 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestInfinityMinPk(0xc00010ed00?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:32 +0x13 fp=0xc000058f70 sp=0xc000058f40 pc=0x497393
testing.tRunner(0xc00010ed00, 0x24f000)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000058fc0 sp=0xc000058f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000058fe0 sp=0xc000058fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000058fe8 sp=0xc000058fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 11 gp=0xc000130700 m=nil [runnable]:
runtime.gopark(0xc000108f28?, 0xc000070000?, 0x0?, 0x0?, 0xc000059dc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000059d78 sp=0xc000059d58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000059df0 sp=0xc000059d78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000059e18 sp=0xc000059df0 pc=0x36c232
testing.(*T).Parallel(0xc00010eea0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000059eb0 sp=0xc000059e18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSerdesMinPk(0xc00010eea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:39 +0x35 fp=0xc000059f70 sp=0xc000059eb0 pc=0x497435
testing.tRunner(0xc00010eea0, 0x24f028)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000059fc0 sp=0xc000059f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000059fe0 sp=0xc000059fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000059fe8 sp=0xc000059fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 12 gp=0xc0001308c0 m=nil [runnable]:
runtime.gopark(0xc000108ff8?, 0xc000070000?, 0x0?, 0x0?, 0xc000138a10?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0001389c0 sp=0xc0001389a0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000138a38 sp=0xc0001389c0 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000138a60 sp=0xc000138a38 pc=0x36c232
testing.(*T).Parallel(0xc00010f040)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000138af8 sp=0xc000138a60 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyMinPk(0xc00010f040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:85 +0x2a fp=0xc000138f70 sp=0xc000138af8 pc=0x4978ca
testing.tRunner(0xc00010f040, 0x24f088)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000138fc0 sp=0xc000138f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000138fe0 sp=0xc000138fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000138fe8 sp=0xc000138fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 13 gp=0xc000130a80 m=7 mp=0xc000180008 [syscall]:
runtime.cgocall(0x4bcf50, 0xc000139df0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000139dc8 sp=0xc000139d90 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc000206040, 0xc000206020, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc000139df0 sp=0xc000139dc8 pc=0x4ac4a5
github.com/supranational/blst/bindings/go.KeyGen({0xc000206020, 0x20, 0xc172dd2179913321?}, {0x0, 0x0, 0x211120?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:233 +0x88 fp=0xc000139e30 sp=0xc000139df0 pc=0x4af8c8
github.com/supranational/blst/bindings/go.genRandomKeyMinPk()
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:477 +0x52 fp=0xc000139e78 sp=0xc000139e30 pc=0x49d9d2
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinPk(0xc00010f1e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:161 +0x2c fp=0xc000139f70 sp=0xc000139e78 pc=0x4985cc
testing.tRunner(0xc00010f1e0, 0x24f068)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000139fc0 sp=0xc000139f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000139fe0 sp=0xc000139fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000139fe8 sp=0xc000139fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 14 gp=0xc000130c40 m=nil [runnable]:
runtime.gopark(0xc000109198?, 0xc000070000?, 0x0?, 0x0?, 0xc00013ade0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013ad90 sp=0xc00013ad70 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013ae08 sp=0xc00013ad90 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013ae30 sp=0xc00013ae08 pc=0x36c232
testing.(*T).Parallel(0xc00010f380)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013aec8 sp=0xc00013ae30 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinPk(0xc00010f380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:180 +0x27 fp=0xc00013af70 sp=0xc00013aec8 pc=0x4989c7
testing.tRunner(0xc00010f380, 0x24f078)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013afc0 sp=0xc00013af70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013afe0 sp=0xc00013afc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013afe8 sp=0xc00013afe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 15 gp=0xc000130e00 m=nil [runnable]:
runtime.gopark(0xc000109268?, 0xc000070000?, 0x0?, 0x0?, 0xc00013bd38?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013bce8 sp=0xc00013bcc8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013bd60 sp=0xc00013bce8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013bd88 sp=0xc00013bd60 pc=0x36c232
testing.(*T).Parallel(0xc00010f520)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013be20 sp=0xc00013bd88 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinPk(0xc00010f520)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:197 +0x2a fp=0xc00013bf70 sp=0xc00013be20 pc=0x498d0a
testing.tRunner(0xc00010f520, 0x24f048)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013bfc0 sp=0xc00013bf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013bfe0 sp=0xc00013bfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013bfe8 sp=0xc00013bfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 16 gp=0xc000130fc0 m=nil [runnable]:
runtime.gopark(0xc000109338?, 0xc000070000?, 0x0?, 0x0?, 0xc000134ac0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000134a70 sp=0xc000134a50 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000134ae8 sp=0xc000134a70 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000134b10 sp=0xc000134ae8 pc=0x36c232
testing.(*T).Parallel(0xc00010f6c0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000134ba8 sp=0xc000134b10 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinPk(0xc00010f6c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:251 +0x2a fp=0xc000134f70 sp=0xc000134ba8 pc=0x49960a
testing.tRunner(0xc00010f6c0, 0x24f038)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000134fc0 sp=0xc000134f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000134fe0 sp=0xc000134fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000134fe8 sp=0xc000134fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 18 gp=0xc000131180 m=nil [runnable]:
runtime.gopark(0xc000109408?, 0xc000070000?, 0x0?, 0x0?, 0xc000135cf0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000135ca0 sp=0xc000135c80 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000135d18 sp=0xc000135ca0 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000135d40 sp=0xc000135d18 pc=0x36c232
testing.(*T).Parallel(0xc00010f860)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000135dd8 sp=0xc000135d40 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestBatchUncompressMinPk(0xc00010f860)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:331 +0x2a fp=0xc000135f70 sp=0xc000135dd8 pc=0x49a58a
testing.tRunner(0xc00010f860, 0x24efb8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000135fc0 sp=0xc000135f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000135fe0 sp=0xc000135fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000135fe8 sp=0xc000135fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 19 gp=0xc000131340 m=nil [runnable]:
runtime.gopark(0xc0001094d8?, 0xc000070000?, 0x0?, 0x0?, 0xc000136d70?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000136d20 sp=0xc000136d00 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000136d98 sp=0xc000136d20 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000136dc0 sp=0xc000136d98 pc=0x36c232
testing.(*T).Parallel(0xc00010fa00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000136e58 sp=0xc000136dc0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinPk(0xc00010fa00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:563 +0x2a fp=0xc000136f70 sp=0xc000136e58 pc=0x49ed6a
testing.tRunner(0xc00010fa00, 0x24f058)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000136fc0 sp=0xc000136f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000136fe0 sp=0xc000136fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000136fe8 sp=0xc000136fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 20 gp=0xc000131500 m=nil [runnable]:
runtime.gopark(0xc0001095a8?, 0xc000070000?, 0x0?, 0x0?, 0xc000137cc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000137c78 sp=0xc000137c58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000137cf0 sp=0xc000137c78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000137d18 sp=0xc000137cf0 pc=0x36c232
testing.(*T).Parallel(0xc00010fba0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000137db0 sp=0xc000137d18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptyMessageMinPk(0xc00010fba0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:609 +0x2a fp=0xc000137f70 sp=0xc000137db0 pc=0x49f36a
testing.tRunner(0xc00010fba0, 0x24efc8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000137fc0 sp=0xc000137f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000137fe0 sp=0xc000137fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000137fe8 sp=0xc000137fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 21 gp=0xc0001316c0 m=nil [chan receive]:
runtime.gopark(0xc000080008?, 0xc0000a6000?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000142bd8 sp=0xc000142bb8 pc=0x3a056e
runtime.chanrecv(0xc0000a0000, 0xc000142cc8, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000142c50 sp=0xc000142bd8 pc=0x36c5ff
runtime.chanrecv1(0x0?, 0x1?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000142c78 sp=0xc000142c50 pc=0x36c232
github.com/supranational/blst/bindings/go.coreAggregateVerifyPkInG1(0xc000142d90, 0x1, 0xc00009e000, 0x0, {0xc000096030, 0x1, 0x1}, {0x4f4780, 0x2b, 0x2b}, ...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:714 +0x416 fp=0xc000142d20 sp=0xc000142c78 pc=0x4b13f6
github.com/supranational/blst/bindings/go.(*_Ctype_struct___5).AggregateVerifyCompressed(0x43f28f?, {0x0?, 0x34b5e8?, 0x29a3ce?}, 0x1, {0xc000096018, 0x1, 0x1}, 0x0, {0xc000096030, ...}, ...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:615 +0x1bb fp=0xc000142dc0 sp=0xc000142d20 pc=0x4b0d1b
github.com/supranational/blst/bindings/go.(*_Ctype_struct___5).VerifyCompressed(...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:530
github.com/supranational/blst/bindings/go.TestEmptySignatureMinPk(0xc00010fd40)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:632 +0x2be fp=0xc000142f70 sp=0xc000142dc0 pc=0x49f95e
testing.tRunner(0xc00010fd40, 0x24efd8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000142fc0 sp=0xc000142f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000142fe0 sp=0xc000142fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000142fe8 sp=0xc000142fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 22 gp=0xc000131880 m=nil [runnable]:
runtime.gopark(0xc000109748?, 0xc000070000?, 0x0?, 0x0?, 0xc000143de8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000143d98 sp=0xc000143d78 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000143e10 sp=0xc000143d98 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000143e38 sp=0xc000143e10 pc=0x36c232
testing.(*T).Parallel(0xc000146000)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000143ed0 sp=0xc000143e38 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMultiScalarP1(0xc000146000)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:638 +0x27 fp=0xc000143f70 sp=0xc000143ed0 pc=0x49f9e7
testing.tRunner(0xc000146000, 0x24f018)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000143fc0 sp=0xc000143f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000143fe0 sp=0xc000143fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000143fe8 sp=0xc000143fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 23 gp=0xc000131a40 m=nil [runnable]:
runtime.gopark(0xc000109818?, 0xc000070000?, 0x0?, 0x0?, 0xc000144e68?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000144e18 sp=0xc000144df8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000144e90 sp=0xc000144e18 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000144eb8 sp=0xc000144e90 pc=0x36c232
testing.(*T).Parallel(0xc0001461a0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000144f50 sp=0xc000144eb8 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestInfinityMinSig(0xc0001461a0?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:36 +0x13 fp=0xc000144f70 sp=0xc000144f50 pc=0x4a16b3
testing.tRunner(0xc0001461a0, 0x24f008)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000144fc0 sp=0xc000144f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000144fe0 sp=0xc000144fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000144fe8 sp=0xc000144fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 24 gp=0xc000131c00 m=nil [runnable]:
runtime.gopark(0xc0001098e8?, 0xc000070000?, 0x0?, 0x0?, 0xc000145dc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000145d78 sp=0xc000145d58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000145df0 sp=0xc000145d78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000145e18 sp=0xc000145df0 pc=0x36c232
testing.(*T).Parallel(0xc000146340)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000145eb0 sp=0xc000145e18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSerdesMinSig(0xc000146340)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:43 +0x35 fp=0xc000145f70 sp=0xc000145eb0 pc=0x4a1735
testing.tRunner(0xc000146340, 0x24f030)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000145fc0 sp=0xc000145f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000145fe0 sp=0xc000145fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000145fe8 sp=0xc000145fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 25 gp=0xc000131dc0 m=nil [runnable]:
runtime.gopark(0xc0001099b8?, 0xc000070000?, 0x0?, 0x0?, 0xc00013eb90?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013eb40 sp=0xc00013eb20 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013ebb8 sp=0xc00013eb40 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013ebe0 sp=0xc00013ebb8 pc=0x36c232
testing.(*T).Parallel(0xc0001464e0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013ec78 sp=0xc00013ebe0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyMinSig(0xc0001464e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:89 +0x2a fp=0xc00013ef70 sp=0xc00013ec78 pc=0x4a1bca
testing.tRunner(0xc0001464e0, 0x24f090)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013efc0 sp=0xc00013ef70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013efe0 sp=0xc00013efc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013efe8 sp=0xc00013efe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 26 gp=0xc00014a000 m=nil [runnable]:
runtime.gopark(0xc000109a88?, 0xc000070000?, 0x0?, 0x0?, 0xc00013fd90?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013fd40 sp=0xc00013fd20 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013fdb8 sp=0xc00013fd40 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013fde0 sp=0xc00013fdb8 pc=0x36c232
testing.(*T).Parallel(0xc000146680)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013fe78 sp=0xc00013fde0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinSig(0xc000146680)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:164 +0x27 fp=0xc00013ff70 sp=0xc00013fe78 pc=0x4a28c7
testing.tRunner(0xc000146680, 0x24f070)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013ffc0 sp=0xc00013ff70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013ffe0 sp=0xc00013ffc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013ffe8 sp=0xc00013ffe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 27 gp=0xc00014a1c0 m=nil [runnable]:
runtime.gopark(0xc000109b58?, 0xc000070000?, 0x0?, 0x0?, 0xc000140de0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000140d90 sp=0xc000140d70 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000140e08 sp=0xc000140d90 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000140e30 sp=0xc000140e08 pc=0x36c232
testing.(*T).Parallel(0xc000146820)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000140ec8 sp=0xc000140e30 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinSig(0xc000146820)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:184 +0x27 fp=0xc000140f70 sp=0xc000140ec8 pc=0x4a2cc7
testing.tRunner(0xc000146820, 0x24f080)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000140fc0 sp=0xc000140f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000140fe0 sp=0xc000140fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000140fe8 sp=0xc000140fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 29 gp=0xc00014a540 m=nil [runnable]:
runtime.gopark(0xc000109cf8?, 0xc000070000?, 0x0?, 0x0?, 0xc000150b80?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000150b30 sp=0xc000150b10 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000150ba8 sp=0xc000150b30 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000150bd0 sp=0xc000150ba8 pc=0x36c232
testing.(*T).Parallel(0xc000146b60)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000150c68 sp=0xc000150bd0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinSig(0xc000146b60)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:255 +0x2a fp=0xc000150f70 sp=0xc000150c68 pc=0x4a390a
testing.tRunner(0xc000146b60, 0x24f040)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000150fc0 sp=0xc000150f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000150fe0 sp=0xc000150fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000150fe8 sp=0xc000150fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 30 gp=0xc00014a700 m=nil [runnable]:
runtime.gopark(0xc000109dc8?, 0xc000070000?, 0x0?, 0x0?, 0xc000151d50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000151d00 sp=0xc000151ce0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000151d78 sp=0xc000151d00 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000151da0 sp=0xc000151d78 pc=0x36c232
testing.(*T).Parallel(0xc000146d00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000151e38 sp=0xc000151da0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestBatchUncompressMinSig(0xc000146d00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:335 +0x2a fp=0xc000151f70 sp=0xc000151e38 pc=0x4a488a
testing.tRunner(0xc000146d00, 0x24efc0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000151fc0 sp=0xc000151f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000151fe0 sp=0xc000151fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000151fe8 sp=0xc000151fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 31 gp=0xc00014a8c0 m=nil [runnable]:
runtime.gopark(0xc000109e98?, 0xc000070000?, 0x0?, 0x0?, 0xc000152d70?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000152d20 sp=0xc000152d00 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000152d98 sp=0xc000152d20 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000152dc0 sp=0xc000152d98 pc=0x36c232
testing.(*T).Parallel(0xc000146ea0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000152e58 sp=0xc000152dc0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinSig(0xc000146ea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:567 +0x2a fp=0xc000152f70 sp=0xc000152e58 pc=0x4a906a
testing.tRunner(0xc000146ea0, 0x24f060)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000152fc0 sp=0xc000152f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000152fe0 sp=0xc000152fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000152fe8 sp=0xc000152fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 32 gp=0xc00014aa80 m=nil [runnable]:
runtime.gopark(0xc000154088?, 0xc000070000?, 0x0?, 0x0?, 0xc000153d28?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000153cd8 sp=0xc000153cb8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000153d50 sp=0xc000153cd8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000153d78 sp=0xc000153d50 pc=0x36c232
testing.(*T).Parallel(0xc000147040)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000153e10 sp=0xc000153d78 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptyMessageMinSig(0xc000147040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:613 +0x2a fp=0xc000153f70 sp=0xc000153e10 pc=0x4a966a
testing.tRunner(0xc000147040, 0x24efd0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000153fc0 sp=0xc000153f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000153fe0 sp=0xc000153fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000153fe8 sp=0xc000153fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 33 gp=0xc00014ac40 m=nil [runnable]:
runtime.gopark(0xc000154158?, 0xc000070000?, 0x0?, 0x0?, 0xc00014cd38?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00014cce8 sp=0xc00014ccc8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00014cd60 sp=0xc00014cce8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00014cd88 sp=0xc00014cd60 pc=0x36c232
testing.(*T).Parallel(0xc0001471e0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00014ce20 sp=0xc00014cd88 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptySignatureMinSig(0xc0001471e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:628 +0x2a fp=0xc00014cf70 sp=0xc00014ce20 pc=0x4a99ca
testing.tRunner(0xc0001471e0, 0x24efe0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00014cfc0 sp=0xc00014cf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00014cfe0 sp=0xc00014cfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00014cfe8 sp=0xc00014cfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 34 gp=0xc00014ae00 m=nil [runnable]:
runtime.gopark(0xc000154228?, 0xc000070000?, 0x0?, 0x0?, 0xc00014dde8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00014dd98 sp=0xc00014dd78 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00014de10 sp=0xc00014dd98 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00014de38 sp=0xc00014de10 pc=0x36c232
testing.(*T).Parallel(0xc000147380)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00014ded0 sp=0xc00014de38 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMultiScalarP2(0xc000147380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:642 +0x27 fp=0xc00014df70 sp=0xc00014ded0 pc=0x4a9ce7
testing.tRunner(0xc000147380, 0x24f020)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00014dfc0 sp=0xc00014df70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00014dfe0 sp=0xc00014dfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00014dfe8 sp=0xc00014dfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 50 gp=0xc000082380 m=nil [runnable]:
runtime.cgocall(0x4be7b0, 0xc000042680)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000042658 sp=0xc000042620 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_go_pairing_init(0xc0000a8000, 0x1, 0x4f4780, 0x2b)
	_cgo_gotypes.go:1729 +0x45 fp=0xc000042680 sp=0xc000042658 pc=0x4af5c5
github.com/supranational/blst/bindings/go.PairingCtx(0x1, {0x4f4780, 0x2b, 0x0?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:323 +0x89 fp=0xc0000426c0 sp=0xc000042680 pc=0x4af9e9
github.com/supranational/blst/bindings/go.coreAggregateVerifyPkInG1.func1()
	/home/vtamara/comp/go/blst/bindings/go/blst.go:653 +0xb8 fp=0xc0000427e0 sp=0xc0000426c0 pc=0x4b1618
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000427e8 sp=0xc0000427e0 pc=0x3d4ba1
created by github.com/supranational/blst/bindings/go.coreAggregateVerifyPkInG1 in goroutine 21
	/home/vtamara/comp/go/blst/bindings/go/blst.go:652 +0x185

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x26ff23f58
rbp    0x4e2a80
rsp    0x26ff23e10
r8     0x510e527f
r9     0x9b05688c
r10    0x1f83d9ab
r11    0x5be0cd19
r12    0xbdb2e9d2
r13    0x61c9cacd
r14    0x528b379c
r15    0x6a09e667
rip    0x4e19e9
rflags 0x10296
cs     0x2b
fs     0x0
gs     0x0
exit status 2
FAIL	github.com/supranational/blst/bindings/go	0.075s
```
## 1.4 ANR output

```
SIGSEGV: segmentation violation
PC=0x24c04e9 m=0 sigcode=2 addr=0x24c1580
signal arrived during cgo execution

goroutine 1 gp=0xc0000061c0 m=0 mp=0x342aea0 [syscall, locked to thread]:
runtime.cgocall(0x24a8e90, 0xc00143fbe0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc00143fbb8 sp=0xc00143fb80 pc=0x14bf7eb
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc0014d6140, 0xc0014d6120, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc00143fbe0 sp=0xc00143fbb8 pc=0x1a70145
github.com/supranational/blst/bindings/go.KeyGen({0xc0014d6120, 0x20, 0xc0014ea150?}, {0x0, 0x0, 0xc0014ea138?})
	/home/vtamara/go/pkg/mod/github.com/supranational/blst@v0.3.11/bindings/go/blst.go:225 +0x95 fp=0xc00143fc20 sp=0xc00143fbe0 pc=0x1a732b5
github.com/ava-labs/avalanchego/utils/crypto/bls.NewSecretKey()
	/home/vtamara/go/pkg/mod/github.com/vtamara/avalanchego@v1.11.1-0.20240305234246-686623b8073f/utils/crypto/bls/secret.go:36 +0x52 fp=0xc00143fc68 sp=0xc00143fc20 pc=0x1a7deb2
github.com/ava-labs/coreth/utils.TestSnowContext()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/utils/snow.go:15 +0x17 fp=0xc00143fcc8 sp=0xc00143fc68 pc=0x1baf937
github.com/ava-labs/coreth/params.init()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/params/config.go:67 +0x295 fp=0xc00143fe20 sp=0xc00143fcc8 pc=0x1bdf5b5
runtime.doInit1(0x25901d0)
	/usr/local/go/src/runtime/proc.go:7172 +0xd7 fp=0xc00143ff50 sp=0xc00143fe20 pc=0x1505ad7
runtime.doInit(...)
	/usr/local/go/src/runtime/proc.go:7139
runtime.main()
	/usr/local/go/src/runtime/proc.go:253 +0x345 fp=0xc00143ffe0 sp=0xc00143ff50 pc=0x14f7585
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00143ffe8 sp=0xc00143ffe0 pc=0x152f7c1

goroutine 2 gp=0xc000006c40 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006efa8 sp=0xc00006ef88 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc00006efe0 sp=0xc00006efa8 pc=0x14f7785
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006efe8 sp=0xc00006efe0 pc=0x152f7c1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007180 m=nil [GC sweep wait]:
runtime.gopark(0x1?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006f780 sp=0xc00006f760 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc00007e000)
	/usr/local/go/src/runtime/mgcsweep.go:318 +0xdf fp=0xc00006f7c8 sp=0xc00006f780 pc=0x14e1a3f
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc00006f7e0 sp=0xc00006f7c8 pc=0x14d6385
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006f7e8 sp=0xc00006f7e0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007340 m=nil [GC scavenge wait]:
runtime.gopark(0x10000?, 0x907bd8?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006ff78 sp=0xc00006ff58 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x3428c40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc00006ffa8 sp=0xc00006ff78 pc=0x14df409
runtime.bgscavenge(0xc00007e000)
	/usr/local/go/src/runtime/mgcscavenge.go:658 +0x59 fp=0xc00006ffc8 sp=0xc00006ffa8 pc=0x14df999
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc00006ffe0 sp=0xc00006ffc8 pc=0x14d6325
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006ffe8 sp=0xc00006ffe0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 5 gp=0xc000007c00 m=nil [finalizer wait]:
runtime.gopark(0xc00006e648?, 0x14c98a5?, 0xa8?, 0x1?, 0xc0000061c0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006e620 sp=0xc00006e600 pc=0x14f790e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc00006e7e0 sp=0xc00006e620 pc=0x14d53c7
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006e7e8 sp=0xc00006e7e0 pc=0x152f7c1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc00027b880 m=nil [GC worker (idle)]:
runtime.gopark(0xc0000707b8?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000070750 sp=0xc000070730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc0000707e0 sp=0xc000070750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000707e8 sp=0xc0000707e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 7 gp=0xc00027ba40 m=nil [GC worker (idle)]:
runtime.gopark(0xc000070fb8?, 0x3?, 0x2a?, 0xba?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000070f50 sp=0xc000070f30 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc000070fe0 sp=0xc000070f50 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000070fe8 sp=0xc000070fe0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 18 gp=0xc000102380 m=nil [GC worker (idle)]:
runtime.gopark(0xc00006a7b8?, 0x3?, 0xec?, 0x53?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006a750 sp=0xc00006a730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc00006a7e0 sp=0xc00006a750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006a7e8 sp=0xc00006a7e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 34 gp=0xc0004e2000 m=3 mp=0xc000075008 [running]:
	goroutine running on other thread; stack unavailable
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 19 gp=0xc0004e2700 m=nil [chan receive]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000071ef8 sp=0xc000071ed8 pc=0x14f790e
runtime.chanrecv(0xc000244300, 0xc000071fb8, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000071f70 sp=0xc000071ef8 pc=0x14c1dff
runtime.chanrecv2(0x0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:447 +0x12 fp=0xc000071f98 sp=0xc000071f70 pc=0x14c1a32
github.com/ava-labs/coreth/metrics.(*meterArbiter).tick(...)
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:293
github.com/ava-labs/coreth/metrics.NewMeter.gowrap2()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0x65 fp=0xc000071fe0 sp=0xc000071f98 pc=0x1ba41c5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000071fe8 sp=0xc000071fe0 pc=0x152f7c1
created by github.com/ava-labs/coreth/metrics.NewMeter in goroutine 1
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0xc5

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x7a8f22dad978
rbp    0x24c1580
rsp    0x7a8f22dad870
r8     0x510e527f
r9     0x9b05688c
r10    0x1f83d9ab
r11    0x5be0cd19
r12    0xbdb2e9d2
r13    0x61c9cacd
r14    0x528b379c
r15    0x6a09e667
rip    0x24c04e9
rflags 0x10296
cs     0x2b
fs     0x0
gs     0x0
```


# 2. Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz (selah) 

## 2.1 dmesg output
```
cpu0 at mainbus0: apid 0 (boot processor)
cpu0: Intel(R) Core(TM) i5-8265U CPU @ 1.60GHz, 1795.82 MHz, 06-8e-0b, patch 000000f4
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,DS,ACPI,MMX,FXSR,SSE,SSE2,SS,HTT,TM,PBE,SSE3,PCLMUL,DTES64,MWAIT,DS-CPL,VMX,EST,TM2,SSSE3,SDBG,FMA3,CX16,xTPR,PDCM,PCID,SSE4.1,SSE4.2,x2APIC,MOVBE,POPCNT,DEADLINE,AES,XSAVE,AVX,F16C,RDRAND,NXE,PAGE1GB,RDTSCP,LONG,LAHF,ABM,3DNOWP,PERF,ITSC,FSGSBASE,TSC_ADJUST,SGX,BMI1,AVX2,SMEP,BMI2,ERMS,INVPCID,MPX,RDSEED,ADX,SMAP,CLFLUSHOPT,PT,SRBDS_CTRL,MD_CLEAR,TSXFA,IBRS,IBPB,STIBP,L1DF,SSBD,SENSOR,ARAT,SKIP_L1DFL,MISC_PKG_CT,ENERGY_FILT,GDS_CTRL,XSAVEOPT,XSAVEC,XGETBV1,XSAVES
cpu0: 32KB 64b/line 8-way D-cache, 32KB 64b/line 8-way I-cache, 256KB 64b/line 4-way L2 cache, 6MB 64b/line 12-way L3 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 24MHz
cpu0: mwait min=64, max=64, C-substates=0.2.1.2.4.1.1.1, IBE
acpicpu0 at acpi0: C3(200@1034 mwait.1@0x60), C2(200@151 mwait.1@0x33), C1(1000@1 mwait.1), PSS
cpu0: using VERW MDS workaround
cpu0: Enhanced SpeedStep 1795 MHz: speeds: 1801, 1800, 1700, 1600, 1500, 1400, 1300, 1200, 1100, 1000, 900, 800, 700, 600, 500, 400 MHz
```

## 2.2 Non-portable test
```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestEmptySignatureMinPk
=== CONT  TestSignVerifyAggregateMinSig
=== CONT  TestSignVerifyAugMinPk
--- PASS: TestEmptySignatureMinPk (0.00s)
=== CONT  TestSignVerifyEncodeMinSig
--- PASS: TestG1HashToCurve (0.00s)
=== CONT  TestMultiScalarP2
--- PASS: TestSignVerifyEncodeMinSig (0.00s)
=== CONT  TestEmptySignatureMinSig
--- PASS: TestEmptySignatureMinSig (0.00s)
=== CONT  TestEmptyMessageMinSig
--- PASS: TestSignVerifyAugMinPk (0.00s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
--- PASS: TestEmptyMessageMinSig (0.00s)
=== CONT  TestBatchUncompressMinSig
--- PASS: TestBatchUncompressMinSig (0.01s)
=== CONT  TestSignMultipleVerifyAggregateMinSig
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinSig (0.01s)
=== CONT  TestSignVerifyMinPk
--- PASS: TestSignVerifyMinPk (0.01s)
=== CONT  TestSerdesMinPk
--- PASS: TestSerdesMinPk (0.00s)
=== CONT  TestInfinityMinPk
--- PASS: TestInfinityMinPk (0.00s)
=== CONT  TestMillerLoopN
--- PASS: TestMillerLoopN (0.06s)
=== CONT  TestExpandMessageXmd
--- PASS: TestExpandMessageXmd (0.00s)
=== CONT  TestG2HashToCurve
--- PASS: TestG2HashToCurve (0.00s)
=== CONT  TestSignVerifyAugMinSig
--- PASS: TestSignVerifyAugMinSig (0.00s)
=== CONT  TestSignVerifyMinSig
--- PASS: TestSignVerifyMinSig (0.01s)
=== CONT  TestSerdesMinSig
--- PASS: TestSerdesMinSig (0.00s)
=== CONT  TestInfinityMinSig
--- PASS: TestInfinityMinSig (0.00s)
=== CONT  TestMultiScalarP1
--- PASS: TestMultiScalarP1 (0.10s)
=== CONT  TestEmptyMessageMinPk
--- PASS: TestEmptyMessageMinPk (0.00s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
--- PASS: TestSignVerifyAggregateMinSig (0.21s)
=== CONT  TestBatchUncompressMinPk
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinPk (0.02s)
=== CONT  TestSignMultipleVerifyAggregateMinPk
--- PASS: TestBatchUncompressMinPk (0.03s)
=== CONT  TestSignVerifyAggregateMinPk
--- PASS: TestMultiScalarP2 (0.26s)
=== CONT  TestSignVerifyEncodeMinPk
--- PASS: TestSignVerifyEncodeMinPk (0.00s)
--- PASS: TestSignMultipleVerifyAggregateMinSig (0.43s)
--- PASS: TestSignVerifyAggregateMinPk (0.26s)
--- PASS: TestSignMultipleVerifyAggregateMinPk (0.59s)
PASS
ok  	github.com/supranational/blst/bindings/go	0.836s
```

## 2.3 Portable test


```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestSignVerifyAugMinPk
=== CONT  TestEmptySignatureMinPk
=== CONT  TestBatchUncompressMinPk
SIGSEGV: segmentation violation
PC=0x4e19e9 m=3 sigcode=2 addr=0x4e2a80
signal arrived during cgo execution

goroutine 26 gp=0xc000083500 m=3 mp=0xc00004b008 [syscall]:
runtime.cgocall(0x4bcf50, 0xc0000e4df0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc0000e4dc8 sp=0xc0000e4d90 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc0000200e0, 0xc0000200c0, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc0000e4df0 sp=0xc0000e4dc8 pc=0x4ac4a5
github.com/supranational/blst/bindings/go.KeyGen({0xc0000200c0, 0x20, 0xc172de3ab520db72?}, {0x0, 0x0, 0x211120?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:233 +0x88 fp=0xc0000e4e30 sp=0xc0000e4df0 pc=0x4af8c8
github.com/supranational/blst/bindings/go.genRandomKeyMinPk()
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:477 +0x52 fp=0xc0000e4e78 sp=0xc0000e4e30 pc=0x49d9d2
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinPk(0xc0000af1e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:161 +0x2c fp=0xc0000e4f70 sp=0xc0000e4e78 pc=0x4985cc
testing.tRunner(0xc0000af1e0, 0x24f068)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e4fc0 sp=0xc0000e4f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e4fe0 sp=0xc0000e4fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e4fe8 sp=0xc0000e4fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 1 gp=0xc0000061c0 m=nil [chan receive]:
runtime.gopark(0x295731f1?, 0xc000054960?, 0x76?, 0x1c?, 0xc000054978?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000054928 sp=0xc000054908 pc=0x3a056e
runtime.chanrecv(0xc0000da070, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000549a0 sp=0xc000054928 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000549c8 sp=0xc0000549a0 pc=0x36c232
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1650 +0x4ab fp=0xc000054b60 sp=0xc0000549c8 pc=0x43fceb
testing.tRunner(0xc0000ae4e0, 0xc000054c70)
	/usr/local/go/src/testing/testing.go:1695 +0x134 fp=0xc000054bb0 sp=0xc000054b60 pc=0x43f7b4
testing.runTests(0xc00009c0c0, {0x50cce0, 0x1c, 0x1c}, {0x1?, 0x42934e?, 0x510920?})
	/usr/local/go/src/testing/testing.go:2159 +0x445 fp=0xc000054ca0 sp=0xc000054bb0 pc=0x442625
testing.(*M).Run(0xc0000a20a0)
	/usr/local/go/src/testing/testing.go:2027 +0x68b fp=0xc000054ed0 sp=0xc000054ca0 pc=0x44102b
main.main()
	_testmain.go:133 +0x16c fp=0xc000054f50 sp=0xc000054ed0 pc=0x4bc92c
runtime.main()
	/usr/local/go/src/runtime/proc.go:271 +0x28b fp=0xc000054fe0 sp=0xc000054f50 pc=0x3a012b
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000054fe8 sp=0xc000054fe0 pc=0x3d4ba1

goroutine 2 gp=0xc000006c40 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000044fa8 sp=0xc000044f88 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc000044fe0 sp=0xc000044fa8 pc=0x3a03e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000044fe8 sp=0xc000044fe0 pc=0x3d4ba1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007180 m=nil [GC sweep wait]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000045780 sp=0xc000045760 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc00006c000)
	/usr/local/go/src/runtime/mgcsweep.go:278 +0x94 fp=0xc0000457c8 sp=0xc000045780 pc=0x38b3b4
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc0000457e0 sp=0xc0000457c8 pc=0x37fde5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000457e8 sp=0xc0000457e0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007340 m=nil [GC scavenge wait]:
runtime.gopark(0xc00006c000?, 0x27b188?, 0x1?, 0x0?, 0xc000007340?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000045f78 sp=0xc000045f58 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x510a40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc000045fa8 sp=0xc000045f78 pc=0x388dc9
runtime.bgscavenge(0xc00006c000)
	/usr/local/go/src/runtime/mgcscavenge.go:653 +0x3c fp=0xc000045fc8 sp=0xc000045fa8 pc=0x38933c
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc000045fe0 sp=0xc000045fc8 pc=0x37fd85
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000045fe8 sp=0xc000045fe0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 18 gp=0xc000082700 m=nil [finalizer wait]:
runtime.gopark(0xc000044648?, 0x373b05?, 0xa8?, 0x1?, 0xc0000061c0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000044620 sp=0xc000044600 pc=0x3a056e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc0000447e0 sp=0xc000044620 pc=0x37ee27
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000447e8 sp=0xc0000447e0 pc=0x3d4ba1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 19 gp=0xc0000828c0 m=nil [runnable]:
os.(*File).Read(0xc00009a160, {0xc000210c00?, 0x400?, 0x400?})
	/usr/local/go/src/os/file.go:114 +0x9d fp=0xc000055db8 sp=0xc000055db0 pc=0x3fa99d
io.ReadAll({0x27d440, 0xc00009a160})
	/usr/local/go/src/io/io.go:712 +0x7e fp=0xc000055e30 sp=0xc000055db8 pc=0x3f79be
io/ioutil.ReadAll(...)
	/usr/local/go/src/io/ioutil/ioutil.go:27
github.com/supranational/blst/bindings/go.jsonG1HashToCurve(0xc0000ae680, {0x24d7d2, 0x3d})
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:45 +0x11d fp=0xc000055f48 sp=0xc000055e30 pc=0x49553d
github.com/supranational/blst/bindings/go.TestG1HashToCurve(0xc0000ae680)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:87 +0x2e fp=0xc000055f70 sp=0xc000055f48 pc=0x495a4e
testing.tRunner(0xc0000ae680, 0x24eff0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000055fc0 sp=0xc000055f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000055fe0 sp=0xc000055fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000055fe8 sp=0xc000055fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 20 gp=0xc000082a80 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc000056e78?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000056de8 sp=0xc000056dc8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000056e60 sp=0xc000056de8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000056e88 sp=0xc000056e60 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc000056eb0 sp=0xc000056e88 pc=0x44088c
testing.(*T).Parallel(0xc0000ae820)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc000056f48 sp=0xc000056eb0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestG2HashToCurve(0xc0000ae820)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:170 +0x18 fp=0xc000056f70 sp=0xc000056f48 pc=0x496678
testing.tRunner(0xc0000ae820, 0x24eff8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000056fc0 sp=0xc000056f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000056fe0 sp=0xc000056fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000056fe8 sp=0xc000056fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 21 gp=0xc000082c40 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc000057e78?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000057de8 sp=0xc000057dc8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000057e60 sp=0xc000057de8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000057e88 sp=0xc000057e60 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc000057eb0 sp=0xc000057e88 pc=0x44088c
testing.(*T).Parallel(0xc0000ae9c0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc000057f48 sp=0xc000057eb0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestExpandMessageXmd(0xc0000ae9c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:224 +0x18 fp=0xc000057f70 sp=0xc000057f48 pc=0x496cd8
testing.tRunner(0xc0000ae9c0, 0x24efe8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000057fc0 sp=0xc000057f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000057fe0 sp=0xc000057fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000057fe8 sp=0xc000057fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 22 gp=0xc000082e00 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000e8b68?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000e8ad8 sp=0xc0000e8ab8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000e8b50 sp=0xc0000e8ad8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000e8b78 sp=0xc0000e8b50 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000e8ba0 sp=0xc0000e8b78 pc=0x44088c
testing.(*T).Parallel(0xc0000aeb60)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000e8c38 sp=0xc0000e8ba0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestMillerLoopN(0xc0000aeb60)
	/home/vtamara/comp/go/blst/bindings/go/blst_miller_loop_test.go:9 +0x2a fp=0xc0000e8f70 sp=0xc0000e8c38 pc=0x496d4a
testing.tRunner(0xc0000aeb60, 0x24f010)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e8fc0 sp=0xc0000e8f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e8fe0 sp=0xc0000e8fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e8fe8 sp=0xc0000e8fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 23 gp=0xc000082fc0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000e9e70?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000e9de0 sp=0xc0000e9dc0 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000e9e58 sp=0xc0000e9de0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000e9e80 sp=0xc0000e9e58 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000e9ea8 sp=0xc0000e9e80 pc=0x44088c
testing.(*T).Parallel(0xc0000aed00)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000e9f40 sp=0xc0000e9ea8 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestInfinityMinPk(0xc0000aed00?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:32 +0x13 fp=0xc0000e9f70 sp=0xc0000e9f40 pc=0x497393
testing.tRunner(0xc0000aed00, 0x24f000)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e9fc0 sp=0xc0000e9f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e9fe0 sp=0xc0000e9fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e9fe8 sp=0xc0000e9fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 24 gp=0xc000083180 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000eade0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000ead50 sp=0xc0000ead30 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000eadc8 sp=0xc0000ead50 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000eadf0 sp=0xc0000eadc8 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000eae18 sp=0xc0000eadf0 pc=0x44088c
testing.(*T).Parallel(0xc0000aeea0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000eaeb0 sp=0xc0000eae18 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSerdesMinPk(0xc0000aeea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:39 +0x35 fp=0xc0000eaf70 sp=0xc0000eaeb0 pc=0x497435
testing.tRunner(0xc0000aeea0, 0x24f028)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000eafc0 sp=0xc0000eaf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000eafe0 sp=0xc0000eafc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000eafe8 sp=0xc0000eafe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 25 gp=0xc000083340 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000eba28?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000eb998 sp=0xc0000eb978 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000eba10 sp=0xc0000eb998 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000eba38 sp=0xc0000eba10 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000eba60 sp=0xc0000eba38 pc=0x44088c
testing.(*T).Parallel(0xc0000af040)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000ebaf8 sp=0xc0000eba60 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyMinPk(0xc0000af040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:85 +0x2a fp=0xc0000ebf70 sp=0xc0000ebaf8 pc=0x4978ca
testing.tRunner(0xc0000af040, 0x24f088)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000ebfc0 sp=0xc0000ebf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000ebfe0 sp=0xc0000ebfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000ebfe8 sp=0xc0000ebfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 27 gp=0xc0000836c0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000e5df8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000e5d68 sp=0xc0000e5d48 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000e5de0 sp=0xc0000e5d68 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000e5e08 sp=0xc0000e5de0 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000e5e30 sp=0xc0000e5e08 pc=0x44088c
testing.(*T).Parallel(0xc0000af380)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000e5ec8 sp=0xc0000e5e30 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinPk(0xc0000af380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:180 +0x27 fp=0xc0000e5f70 sp=0xc0000e5ec8 pc=0x4989c7
testing.tRunner(0xc0000af380, 0x24f078)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e5fc0 sp=0xc0000e5f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e5fe0 sp=0xc0000e5fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e5fe8 sp=0xc0000e5fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 28 gp=0xc000083880 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000e6d50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000e6cc0 sp=0xc0000e6ca0 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000e6d38 sp=0xc0000e6cc0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000e6d60 sp=0xc0000e6d38 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000e6d88 sp=0xc0000e6d60 pc=0x44088c
testing.(*T).Parallel(0xc0000af520)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000e6e20 sp=0xc0000e6d88 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinPk(0xc0000af520)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:197 +0x2a fp=0xc0000e6f70 sp=0xc0000e6e20 pc=0x498d0a
testing.tRunner(0xc0000af520, 0x24f048)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e6fc0 sp=0xc0000e6f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e6fe0 sp=0xc0000e6fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e6fe8 sp=0xc0000e6fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 29 gp=0xc000083a40 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000e7ad8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000e7a48 sp=0xc0000e7a28 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000e7ac0 sp=0xc0000e7a48 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000e7ae8 sp=0xc0000e7ac0 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000e7b10 sp=0xc0000e7ae8 pc=0x44088c
testing.(*T).Parallel(0xc0000af6c0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000e7ba8 sp=0xc0000e7b10 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinPk(0xc0000af6c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:251 +0x2a fp=0xc0000e7f70 sp=0xc0000e7ba8 pc=0x49960a
testing.tRunner(0xc0000af6c0, 0x24f038)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000e7fc0 sp=0xc0000e7f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000e7fe0 sp=0xc0000e7fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000e7fe8 sp=0xc0000e7fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 30 gp=0xc000083c00 m=nil [runnable]:
fmt.(*pp).free(0xc000182000?)
	/usr/local/go/src/fmt/print.go:161 +0xef fp=0xc0000f2d80 sp=0xc0000f2d78 pc=0x41aaaf
fmt.Sprintf({0x244ee7, 0x14}, {0xc0000f2f40, 0x1, 0x1})
	/usr/local/go/src/fmt/print.go:241 +0x7a fp=0xc0000f2dd8 sp=0xc0000f2d80 pc=0x41ae7a
github.com/supranational/blst/bindings/go.TestBatchUncompressMinPk(0xc0000af860)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:337 +0xdd fp=0xc0000f2f70 sp=0xc0000f2dd8 pc=0x49a63d
testing.tRunner(0xc0000af860, 0x24efb8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f2fc0 sp=0xc0000f2f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f2fe0 sp=0xc0000f2fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f2fe8 sp=0xc0000f2fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 31 gp=0xc000083dc0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000f3d88?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000f3cf8 sp=0xc0000f3cd8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000f3d70 sp=0xc0000f3cf8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000f3d98 sp=0xc0000f3d70 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000f3dc0 sp=0xc0000f3d98 pc=0x44088c
testing.(*T).Parallel(0xc0000afa00)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000f3e58 sp=0xc0000f3dc0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinPk(0xc0000afa00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:563 +0x2a fp=0xc0000f3f70 sp=0xc0000f3e58 pc=0x49ed6a
testing.tRunner(0xc0000afa00, 0x24f058)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f3fc0 sp=0xc0000f3f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f3fe0 sp=0xc0000f3fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f3fe8 sp=0xc0000f3fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 32 gp=0xc0000f6000 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000f4ce0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000f4c50 sp=0xc0000f4c30 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000f4cc8 sp=0xc0000f4c50 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000f4cf0 sp=0xc0000f4cc8 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000f4d18 sp=0xc0000f4cf0 pc=0x44088c
testing.(*T).Parallel(0xc0000afba0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000f4db0 sp=0xc0000f4d18 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestEmptyMessageMinPk(0xc0000afba0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:609 +0x2a fp=0xc0000f4f70 sp=0xc0000f4db0 pc=0x49f36a
testing.tRunner(0xc0000afba0, 0x24efc8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f4fc0 sp=0xc0000f4f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f4fe0 sp=0xc0000f4fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f4fe8 sp=0xc0000f4fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 33 gp=0xc0000f61c0 m=nil [runnable]:
runtime.cgocall(0x4bd110, 0xc0000f5dc0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc0000f5d98 sp=0xc0000f5d60 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_p1_affine_compress(0xc00011e030, 0xc000126000)
	_cgo_gotypes.go:612 +0x3f fp=0xc0000f5dc0 sp=0xc0000f5d98 pc=0x4ac81f
github.com/supranational/blst/bindings/go.(*_Ctype_struct___4).Compress(...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:1717
github.com/supranational/blst/bindings/go.TestEmptySignatureMinPk(0xc0000afd40)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:632 +0x17d fp=0xc0000f5f70 sp=0xc0000f5dc0 pc=0x49f81d
testing.tRunner(0xc0000afd40, 0x24efd8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f5fc0 sp=0xc0000f5f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f5fe0 sp=0xc0000f5fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f5fe8 sp=0xc0000f5fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 34 gp=0xc0000f6380 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000eee00?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000eed70 sp=0xc0000eed50 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000eede8 sp=0xc0000eed70 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000eee10 sp=0xc0000eede8 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000eee38 sp=0xc0000eee10 pc=0x44088c
testing.(*T).Parallel(0xc0000f8000)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000eeed0 sp=0xc0000eee38 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestMultiScalarP1(0xc0000f8000)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:638 +0x27 fp=0xc0000eef70 sp=0xc0000eeed0 pc=0x49f9e7
testing.tRunner(0xc0000f8000, 0x24f018)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000eefc0 sp=0xc0000eef70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000eefe0 sp=0xc0000eefc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000eefe8 sp=0xc0000eefe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 35 gp=0xc0000f6540 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000efe80?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000efdf0 sp=0xc0000efdd0 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000efe68 sp=0xc0000efdf0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000efe90 sp=0xc0000efe68 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000efeb8 sp=0xc0000efe90 pc=0x44088c
testing.(*T).Parallel(0xc0000f81a0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000eff50 sp=0xc0000efeb8 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestInfinityMinSig(0xc0000f81a0?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:36 +0x13 fp=0xc0000eff70 sp=0xc0000eff50 pc=0x4a16b3
testing.tRunner(0xc0000f81a0, 0x24f008)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000effc0 sp=0xc0000eff70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000effe0 sp=0xc0000effc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000effe8 sp=0xc0000effe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 36 gp=0xc0000f6700 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000f0de0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000f0d50 sp=0xc0000f0d30 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000f0dc8 sp=0xc0000f0d50 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000f0df0 sp=0xc0000f0dc8 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000f0e18 sp=0xc0000f0df0 pc=0x44088c
testing.(*T).Parallel(0xc0000f8340)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000f0eb0 sp=0xc0000f0e18 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSerdesMinSig(0xc0000f8340)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:43 +0x35 fp=0xc0000f0f70 sp=0xc0000f0eb0 pc=0x4a1735
testing.tRunner(0xc0000f8340, 0x24f030)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f0fc0 sp=0xc0000f0f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f0fe0 sp=0xc0000f0fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f0fe8 sp=0xc0000f0fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 37 gp=0xc0000f68c0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc0000f1ba8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0000f1b18 sp=0xc0000f1af8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc0000f1b90 sp=0xc0000f1b18 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc0000f1bb8 sp=0xc0000f1b90 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc0000f1be0 sp=0xc0000f1bb8 pc=0x44088c
testing.(*T).Parallel(0xc0000f84e0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc0000f1c78 sp=0xc0000f1be0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyMinSig(0xc0000f84e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:89 +0x2a fp=0xc0000f1f70 sp=0xc0000f1c78 pc=0x4a1bca
testing.tRunner(0xc0000f84e0, 0x24f090)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc0000f1fc0 sp=0xc0000f1f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc0000f1fe0 sp=0xc0000f1fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000f1fe8 sp=0xc0000f1fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 38 gp=0xc0000f6a80 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010cda8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010cd18 sp=0xc00010ccf8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010cd90 sp=0xc00010cd18 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010cdb8 sp=0xc00010cd90 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010cde0 sp=0xc00010cdb8 pc=0x44088c
testing.(*T).Parallel(0xc0000f8680)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010ce78 sp=0xc00010cde0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinSig(0xc0000f8680)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:164 +0x27 fp=0xc00010cf70 sp=0xc00010ce78 pc=0x4a28c7
testing.tRunner(0xc0000f8680, 0x24f070)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010cfc0 sp=0xc00010cf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010cfe0 sp=0xc00010cfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010cfe8 sp=0xc00010cfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 39 gp=0xc0000f6c40 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010ddf8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010dd68 sp=0xc00010dd48 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010dde0 sp=0xc00010dd68 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010de08 sp=0xc00010dde0 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010de30 sp=0xc00010de08 pc=0x44088c
testing.(*T).Parallel(0xc0000f8820)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010dec8 sp=0xc00010de30 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinSig(0xc0000f8820)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:184 +0x27 fp=0xc00010df70 sp=0xc00010dec8 pc=0x4a2cc7
testing.tRunner(0xc0000f8820, 0x24f080)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010dfc0 sp=0xc00010df70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010dfe0 sp=0xc00010dfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010dfe8 sp=0xc00010dfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 40 gp=0xc0000f6e00 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010ed50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010ecc0 sp=0xc00010eca0 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010ed38 sp=0xc00010ecc0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010ed60 sp=0xc00010ed38 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010ed88 sp=0xc00010ed60 pc=0x44088c
testing.(*T).Parallel(0xc0000f89c0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010ee20 sp=0xc00010ed88 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinSig(0xc0000f89c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:201 +0x2a fp=0xc00010ef70 sp=0xc00010ee20 pc=0x4a300a
testing.tRunner(0xc0000f89c0, 0x24f050)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010efc0 sp=0xc00010ef70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010efe0 sp=0xc00010efc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010efe8 sp=0xc00010efe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 41 gp=0xc0000f6fc0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010fb98?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010fb08 sp=0xc00010fae8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010fb80 sp=0xc00010fb08 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010fba8 sp=0xc00010fb80 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010fbd0 sp=0xc00010fba8 pc=0x44088c
testing.(*T).Parallel(0xc0000f8b60)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010fc68 sp=0xc00010fbd0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinSig(0xc0000f8b60)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:255 +0x2a fp=0xc00010ff70 sp=0xc00010fc68 pc=0x4a390a
testing.tRunner(0xc0000f8b60, 0x24f040)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010ffc0 sp=0xc00010ff70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010ffe0 sp=0xc00010ffc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010ffe8 sp=0xc00010ffe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 42 gp=0xc0000f7180 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc000108d68?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000108cd8 sp=0xc000108cb8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000108d50 sp=0xc000108cd8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000108d78 sp=0xc000108d50 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc000108da0 sp=0xc000108d78 pc=0x44088c
testing.(*T).Parallel(0xc0000f8d00)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc000108e38 sp=0xc000108da0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestBatchUncompressMinSig(0xc0000f8d00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:335 +0x2a fp=0xc000108f70 sp=0xc000108e38 pc=0x4a488a
testing.tRunner(0xc0000f8d00, 0x24efc0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000108fc0 sp=0xc000108f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000108fe0 sp=0xc000108fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000108fe8 sp=0xc000108fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 43 gp=0xc0000f7340 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc000109d88?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000109cf8 sp=0xc000109cd8 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000109d70 sp=0xc000109cf8 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000109d98 sp=0xc000109d70 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc000109dc0 sp=0xc000109d98 pc=0x44088c
testing.(*T).Parallel(0xc0000f8ea0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc000109e58 sp=0xc000109dc0 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinSig(0xc0000f8ea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:567 +0x2a fp=0xc000109f70 sp=0xc000109e58 pc=0x4a906a
testing.tRunner(0xc0000f8ea0, 0x24f060)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000109fc0 sp=0xc000109f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000109fe0 sp=0xc000109fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000109fe8 sp=0xc000109fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 44 gp=0xc0000f7500 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010ad40?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010acb0 sp=0xc00010ac90 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010ad28 sp=0xc00010acb0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010ad50 sp=0xc00010ad28 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010ad78 sp=0xc00010ad50 pc=0x44088c
testing.(*T).Parallel(0xc0000f9040)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010ae10 sp=0xc00010ad78 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestEmptyMessageMinSig(0xc0000f9040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:613 +0x2a fp=0xc00010af70 sp=0xc00010ae10 pc=0x4a966a
testing.tRunner(0xc0000f9040, 0x24efd0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010afc0 sp=0xc00010af70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010afe0 sp=0xc00010afc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010afe8 sp=0xc00010afe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 45 gp=0xc0000f76c0 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc00010bd50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00010bcc0 sp=0xc00010bca0 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00010bd38 sp=0xc00010bcc0 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00010bd60 sp=0xc00010bd38 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc00010bd88 sp=0xc00010bd60 pc=0x44088c
testing.(*T).Parallel(0xc0000f91e0)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc00010be20 sp=0xc00010bd88 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestEmptySignatureMinSig(0xc0000f91e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:628 +0x2a fp=0xc00010bf70 sp=0xc00010be20 pc=0x4a99ca
testing.tRunner(0xc0000f91e0, 0x24efe0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00010bfc0 sp=0xc00010bf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00010bfe0 sp=0xc00010bfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00010bfe8 sp=0xc00010bfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 46 gp=0xc0000f7880 m=nil [chan receive]:
runtime.gopark(0x3a056e?, 0xc0000061c0?, 0x8?, 0x8f?, 0xc000114e00?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000114d70 sp=0xc000114d50 pc=0x3a056e
runtime.chanrecv(0xc00008e180, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000114de8 sp=0xc000114d70 pc=0x36c5ff
runtime.chanrecv1(0xc00008e1e0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000114e10 sp=0xc000114de8 pc=0x36c232
testing.(*testContext).waitParallel(0xc0000cc0a0)
	/usr/local/go/src/testing/testing.go:1817 +0xac fp=0xc000114e38 sp=0xc000114e10 pc=0x44088c
testing.(*T).Parallel(0xc0000f9380)
	/usr/local/go/src/testing/testing.go:1484 +0x229 fp=0xc000114ed0 sp=0xc000114e38 pc=0x43f4e9
github.com/supranational/blst/bindings/go.TestMultiScalarP2(0xc0000f9380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:642 +0x27 fp=0xc000114f70 sp=0xc000114ed0 pc=0x4a9ce7
testing.tRunner(0xc0000f9380, 0x24f020)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000114fc0 sp=0xc000114f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000114fe0 sp=0xc000114fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000114fe8 sp=0xc000114fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x2705fb018
rbp    0x4e2a80
rsp    0x2705faed0
r8     0x510e527f
r9     0x9b05688c
r10    0x1f83d9ab
r11    0x5be0cd19
r12    0xbdb2e9d2
r13    0x61c9cacd
r14    0x528b379c
r15    0x6a09e667
rip    0x4e19e9
rflags 0x10296
cs     0x2b
fs     0x0
gs     0x0
exit status 2
FAIL	github.com/supranational/blst/bindings/go	0.072s
```

## 2.4 ANR otput

```
SIGSEGV: segmentation violation
PC=0x24c04e9 m=0 sigcode=2 addr=0x24c1580
signal arrived during cgo execution

goroutine 1 gp=0xc0000061c0 m=0 mp=0x342aea0 [syscall, locked to thread]:
runtime.cgocall(0x24a8e90, 0xc00113fbe0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc00113fbb8 sp=0xc00113fb80 pc=0x14bf7eb
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc0009fb760, 0xc0009fb740, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc00113fbe0 sp=0xc00113fbb8 pc=0x1a70145
github.com/supranational/blst/bindings/go.KeyGen({0xc0009fb740, 0x20, 0xc0009ef618?}, {0x0, 0x0, 0xc0009ef600?})
	/home/vtamara/go/pkg/mod/github.com/supranational/blst@v0.3.11/bindings/go/blst.go:225 +0x95 fp=0xc00113fc20 sp=0xc00113fbe0 pc=0x1a732b5
github.com/ava-labs/avalanchego/utils/crypto/bls.NewSecretKey()
	/home/vtamara/go/pkg/mod/github.com/vtamara/avalanchego@v1.11.1-0.20240305234246-686623b8073f/utils/crypto/bls/secret.go:36 +0x52 fp=0xc00113fc68 sp=0xc00113fc20 pc=0x1a7deb2
github.com/ava-labs/coreth/utils.TestSnowContext()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/utils/snow.go:15 +0x17 fp=0xc00113fcc8 sp=0xc00113fc68 pc=0x1baf937
github.com/ava-labs/coreth/params.init()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/params/config.go:67 +0x295 fp=0xc00113fe20 sp=0xc00113fcc8 pc=0x1bdf5b5
runtime.doInit1(0x25901d0)
	/usr/local/go/src/runtime/proc.go:7172 +0xd7 fp=0xc00113ff50 sp=0xc00113fe20 pc=0x1505ad7
runtime.doInit(...)
	/usr/local/go/src/runtime/proc.go:7139
runtime.main()
	/usr/local/go/src/runtime/proc.go:253 +0x345 fp=0xc00113ffe0 sp=0xc00113ff50 pc=0x14f7585
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00113ffe8 sp=0xc00113ffe0 pc=0x152f7c1

goroutine 2 gp=0xc000006c40 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006efa8 sp=0xc00006ef88 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc00006efe0 sp=0xc00006efa8 pc=0x14f7785
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006efe8 sp=0xc00006efe0 pc=0x152f7c1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007180 m=nil [GC sweep wait]:
runtime.gopark(0x1?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006f780 sp=0xc00006f760 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc00007e000)
	/usr/local/go/src/runtime/mgcsweep.go:318 +0xdf fp=0xc00006f7c8 sp=0xc00006f780 pc=0x14e1a3f
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc00006f7e0 sp=0xc00006f7c8 pc=0x14d6385
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006f7e8 sp=0xc00006f7e0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007340 m=nil [GC scavenge wait]:
runtime.gopark(0x10000?, 0x907bd8?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006ff78 sp=0xc00006ff58 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x3428c40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc00006ffa8 sp=0xc00006ff78 pc=0x14df409
runtime.bgscavenge(0xc00007e000)
	/usr/local/go/src/runtime/mgcscavenge.go:658 +0x59 fp=0xc00006ffc8 sp=0xc00006ffa8 pc=0x14df999
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc00006ffe0 sp=0xc00006ffc8 pc=0x14d6325
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006ffe8 sp=0xc00006ffe0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 5 gp=0xc000007c00 m=nil [finalizer wait]:
runtime.gopark(0xc00006e648?, 0x14c98a5?, 0xa8?, 0x1?, 0xc0000061c0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006e620 sp=0xc00006e600 pc=0x14f790e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc00006e7e0 sp=0xc00006e620 pc=0x14d53c7
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006e7e8 sp=0xc00006e7e0 pc=0x152f7c1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc00027b880 m=nil [GC worker (idle)]:
runtime.gopark(0x34943c0?, 0x3?, 0x73?, 0xd4?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000070750 sp=0xc000070730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc0000707e0 sp=0xc000070750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000707e8 sp=0xc0000707e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 18 gp=0xc0004e0000 m=nil [GC worker (idle)]:
runtime.gopark(0x34943c0?, 0x3?, 0x1?, 0xbe?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006a750 sp=0xc00006a730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc00006a7e0 sp=0xc00006a750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006a7e8 sp=0xc00006a7e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 7 gp=0xc00027ba40 m=nil [GC worker (idle)]:
runtime.gopark(0x34943c0?, 0x3?, 0x5b?, 0xc?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000070f50 sp=0xc000070f30 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc000070fe0 sp=0xc000070f50 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000070fe8 sp=0xc000070fe0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 19 gp=0xc0004e01c0 m=nil [GC worker (idle)]:
runtime.gopark(0x34943c0?, 0x1?, 0x40?, 0xa3?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006af50 sp=0xc00006af30 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc00006afe0 sp=0xc00006af50 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006afe8 sp=0xc00006afe0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 8 gp=0xc000102c40 m=nil [chan receive]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006b6f8 sp=0xc00006b6d8 pc=0x14f790e
runtime.chanrecv(0xc00009a3c0, 0xc00006b7b8, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00006b770 sp=0xc00006b6f8 pc=0x14c1dff
runtime.chanrecv2(0x0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:447 +0x12 fp=0xc00006b798 sp=0xc00006b770 pc=0x14c1a32
github.com/ava-labs/coreth/metrics.(*meterArbiter).tick(...)
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:293
github.com/ava-labs/coreth/metrics.NewMeter.gowrap2()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0x65 fp=0xc00006b7e0 sp=0xc00006b798 pc=0x1ba41c5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006b7e8 sp=0xc00006b7e0 pc=0x152f7c1
created by github.com/ava-labs/coreth/metrics.NewMeter in goroutine 1
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0xc5

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x742dcdc9a298
rbp    0x24c1580
rsp    0x742dcdc9a190
r8     0x510e527f
r9     0x9b05688c
r10    0x1f83d9ab
r11    0x5be0cd19
r12    0xbdb2e9d2
r13    0x61c9cacd
r14    0x528b379c
r15    0x6a09e667
rip    0x24c04e9
rflags 0x10296
cs     0x2b
fs     0x0
gs     0x0
```

# 3. AMD Ryzen 5 4600G  3700.01 MHz (kadosh)

## 3.1 dmesg

```
cpu0: AMD Ryzen 5 4600G with Radeon Graphics, 3700.01 MHz, 17-60-01, patch 08600106
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,MMX,FXSR,SSE,SSE2,HTT,SSE3,PCLMUL,MWAIT,SSSE3,FMA3,CX16,SSE4.1,SSE4.2,x2APIC,MOVBE,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,MMXX,FFXSR,PAGE1GB,RDTSCP,LONG,LAHF,CMPLEG,SVM,EAPICSP,AMCR8,ABM,SSE4A,MASSE,3DNOWP,OSVW,IBS,SKINIT,TCE,TOPEXT,CPCTR,DBKP,PCTRL3,MWAITX,HWPSTATE,ITSC,FSGSBASE,BMI1,AVX2,SMEP,BMI2,PQM,RDSEED,ADX,SMAP,CLFLUSHOPT,CLWB,SHA,UMIP,IBPB,IBRS,STIBP,IBRS_PREF,IBRS_SM,SSBD,XSAVEOPT,XSAVEC,XGETBV1,XSAVES
cpu0: 32KB 64b/line 8-way D-cache, 32KB 64b/line 8-way I-cache, 512KB 64b/line 8-way L2 cache, 4MB 64b/line 16-way L3 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 100MHz
cpu0: mwait min=64, max=64, C-substates=1.1, IBE
acpicpu0 at acpi0: C3(0@350 io@0x415), C2(0@18 io@0x414), C1(0@1 mwait), PSS
cpu0: 3700 MHz: speeds: 3700 1700 1400 MHz
```

## 3.2 Tests non portable

```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestEmptySignatureMinPk
=== CONT  TestSignVerifyAugMinPk
=== CONT  TestSignVerifyMinSig
--- PASS: TestEmptySignatureMinPk (0.00s)
=== CONT  TestSerdesMinSig
=== CONT  TestSignVerifyAggregateMinSig
=== CONT  TestEmptyMessageMinSig
--- PASS: TestSerdesMinSig (0.00s)
=== CONT  TestInfinityMinSig
--- PASS: TestInfinityMinSig (0.00s)
=== CONT  TestMultiScalarP1
--- PASS: TestEmptyMessageMinSig (0.00s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
--- PASS: TestSignVerifyAugMinPk (0.00s)
=== CONT  TestBatchUncompressMinSig
--- PASS: TestSignVerifyMinSig (0.01s)
=== CONT  TestSignMultipleVerifyAggregateMinSig
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinSig (0.01s)
=== CONT  TestMultiScalarP2
--- PASS: TestBatchUncompressMinSig (0.01s)
=== CONT  TestEmptySignatureMinSig
--- PASS: TestEmptySignatureMinSig (0.00s)
=== CONT  TestEmptyMessageMinPk
--- PASS: TestEmptyMessageMinPk (0.00s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinPk (0.02s)
=== CONT  TestBatchUncompressMinPk
--- PASS: TestG1HashToCurve (0.04s)
=== CONT  TestSignMultipleVerifyAggregateMinPk
--- PASS: TestBatchUncompressMinPk (0.03s)
=== CONT  TestSignVerifyAggregateMinPk
--- PASS: TestMultiScalarP1 (0.08s)
=== CONT  TestSignVerifyEncodeMinPk
--- PASS: TestSignVerifyEncodeMinPk (0.00s)
=== CONT  TestSignVerifyEncodeMinSig
--- PASS: TestSignVerifyEncodeMinSig (0.00s)
=== CONT  TestSignVerifyAugMinSig
--- PASS: TestSignVerifyAugMinSig (0.00s)
=== CONT  TestInfinityMinPk
--- PASS: TestInfinityMinPk (0.00s)
=== CONT  TestSignVerifyMinPk
--- PASS: TestSignVerifyMinPk (0.01s)
=== CONT  TestSerdesMinPk
--- PASS: TestSerdesMinPk (0.00s)
=== CONT  TestExpandMessageXmd
--- PASS: TestExpandMessageXmd (0.00s)
=== CONT  TestMillerLoopN
--- PASS: TestMillerLoopN (0.04s)
=== CONT  TestG2HashToCurve
--- PASS: TestG2HashToCurve (0.00s)
--- PASS: TestSignVerifyAggregateMinSig (0.17s)
--- PASS: TestMultiScalarP2 (0.19s)
--- PASS: TestSignVerifyAggregateMinPk (0.23s)
--- PASS: TestSignMultipleVerifyAggregateMinSig (0.35s)
--- PASS: TestSignMultipleVerifyAggregateMinPk (0.53s)
PASS
ok  	github.com/supranational/blst/bindings/go	0.576s
```

## 3.3 Portable Tests

```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestEmptySignatureMinPk
=== CONT  TestSignVerifyAggregateMinSig
--- PASS: TestEmptySignatureMinPk (0.00s)
=== CONT  TestSignVerifyEncodeMinSig
=== CONT  TestSignVerifyAugMinPk
=== CONT  TestBatchUncompressMinPk
=== CONT  TestEmptyMessageMinPk
--- PASS: TestG1HashToCurve (0.00s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
--- PASS: TestEmptyMessageMinPk (0.00s)
=== CONT  TestSignVerifyAggregateMinPk
--- PASS: TestSignVerifyEncodeMinSig (0.00s)
=== CONT  TestSignMultipleVerifyAggregateMinPk
--- PASS: TestSignVerifyAugMinPk (0.00s)
=== CONT  TestSignVerifyEncodeMinPk
--- PASS: TestSignVerifyEncodeMinPk (0.00s)
=== CONT  TestEmptyMessageMinSig
--- PASS: TestEmptyMessageMinSig (0.00s)
=== CONT  TestMultiScalarP2
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinPk (0.02s)
=== CONT  TestEmptySignatureMinSig
--- PASS: TestEmptySignatureMinSig (0.00s)
=== CONT  TestSerdesMinSig
--- PASS: TestSerdesMinSig (0.00s)
=== CONT  TestSignVerifyAugMinSig
--- PASS: TestSignVerifyAugMinSig (0.00s)
=== CONT  TestSignVerifyMinSig
--- PASS: TestBatchUncompressMinPk (0.02s)
=== CONT  TestInfinityMinSig
--- PASS: TestInfinityMinSig (0.00s)
=== CONT  TestInfinityMinPk
--- PASS: TestInfinityMinPk (0.00s)
=== CONT  TestSignVerifyMinPk
--- PASS: TestSignVerifyMinSig (0.01s)
=== CONT  TestSerdesMinPk
--- PASS: TestSerdesMinPk (0.00s)
=== CONT  TestMultiScalarP1
--- PASS: TestSignVerifyMinPk (0.01s)
=== CONT  TestExpandMessageXmd
--- PASS: TestExpandMessageXmd (0.00s)
=== CONT  TestMillerLoopN
--- PASS: TestMillerLoopN (0.04s)
=== CONT  TestG2HashToCurve
--- PASS: TestG2HashToCurve (0.00s)
=== CONT  TestBatchUncompressMinSig
--- PASS: TestBatchUncompressMinSig (0.01s)
=== CONT  TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
--- PASS: TestSignVerifyAggregateValidatesInfinitePubkeyMinSig (0.01s)
=== CONT  TestSignMultipleVerifyAggregateMinSig
--- PASS: TestMultiScalarP1 (0.09s)
--- PASS: TestSignVerifyAggregateMinSig (0.17s)
--- PASS: TestMultiScalarP2 (0.19s)
--- PASS: TestSignVerifyAggregateMinPk (0.23s)
--- PASS: TestSignMultipleVerifyAggregateMinSig (0.34s)
--- PASS: TestSignMultipleVerifyAggregateMinPk (0.52s)
PASS
ok  	github.com/supranational/blst/bindings/go	0.529s
```

## 3.4 ANR output
```
avalanche-network-runner commands

Usage:
  avalanche-network-runner [command]

Available Commands:
  completion  Generate the autocompletion script for the specified shell
  control     Network runner control commands.
  help        Help about any command
  ping        Pings the server.
  server      Starts a network runner server.

Flags:
  -h, --help      help for avalanche-network-runner
  -v, --version   version for avalanche-network-runner

Use "avalanche-network-runner [command] --help" for more information about a command.
```

# 4. AMD FX(tm)-8350 Eight-Core Processor, 4000.42

## 4.1 dmesg output
```
cpu0: AMD FX(tm)-8350 Eight-Core Processor, 4334.60 MHz, 15-02-00, patch 0600081f
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,MMX,FXSR,SSE,SSE2,HTT,SSE3,PCLMUL,MWAIT,SSSE3,FMA3,CX16,SSE4.1,SSE4.2,POPCNT,AES,XSAVE,AVX,F16C,NXE,MMXX,FFXSR,PAGE1GB,RDTSCP,LONG,LAHF,CMPLEG,SVM,EAPICSP,AMCR8,ABM,SSE4A,MASSE,3DNOWP,OSVW,IBS,XOP,SKINIT,WDT,FMA4,TCE,NODEID,TBM,TOPEXT,CPCTR,HWPSTATE,ITSC,BMI1
cpu0: 16KB 64b/line 4-way D-cache, 64KB 64b/line 2-way I-cache, 2MB 64b/line 16-way L2 cache, 8MB 64b/line 64-way L3 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 216MHz
cpu0: mwait min=64, max=64, IBE
acpicpu0 at acpi0: C2(0@100 io@0x815), C1(@1 halt!), PSS
cpu0: 4334 MHz: speeds: 4000 3400 2800 2100 1400 MHz
```

## 4.2 Nonportable tests

```
Caught SIGILL in blst_cgo_init, consult <blst>/bindings/go/README.md.
exit status 132
FAIL    github.com/supranational/blst/bindings/go       0.003s
```

## 4.3 Portable tests 

```
=== RUN   TestG1HashToCurve
=== PAUSE TestG1HashToCurve
=== RUN   TestG2HashToCurve
=== PAUSE TestG2HashToCurve
=== RUN   TestExpandMessageXmd
=== PAUSE TestExpandMessageXmd
=== RUN   TestMillerLoopN
=== PAUSE TestMillerLoopN
=== RUN   TestInfinityMinPk
=== PAUSE TestInfinityMinPk
=== RUN   TestSerdesMinPk
=== PAUSE TestSerdesMinPk
=== RUN   TestSignVerifyMinPk
=== PAUSE TestSignVerifyMinPk
=== RUN   TestSignVerifyAugMinPk
=== PAUSE TestSignVerifyAugMinPk
=== RUN   TestSignVerifyEncodeMinPk
=== PAUSE TestSignVerifyEncodeMinPk
=== RUN   TestSignVerifyAggregateMinPk
=== PAUSE TestSignVerifyAggregateMinPk
=== RUN   TestSignMultipleVerifyAggregateMinPk
=== PAUSE TestSignMultipleVerifyAggregateMinPk
=== RUN   TestBatchUncompressMinPk
=== PAUSE TestBatchUncompressMinPk
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinPk
=== RUN   TestEmptyMessageMinPk
=== PAUSE TestEmptyMessageMinPk
=== RUN   TestEmptySignatureMinPk
=== PAUSE TestEmptySignatureMinPk
=== RUN   TestMultiScalarP1
=== PAUSE TestMultiScalarP1
=== RUN   TestInfinityMinSig
=== PAUSE TestInfinityMinSig
=== RUN   TestSerdesMinSig
=== PAUSE TestSerdesMinSig
=== RUN   TestSignVerifyMinSig
=== PAUSE TestSignVerifyMinSig
=== RUN   TestSignVerifyAugMinSig
=== PAUSE TestSignVerifyAugMinSig
=== RUN   TestSignVerifyEncodeMinSig
=== PAUSE TestSignVerifyEncodeMinSig
=== RUN   TestSignVerifyAggregateMinSig
=== PAUSE TestSignVerifyAggregateMinSig
=== RUN   TestSignMultipleVerifyAggregateMinSig
=== PAUSE TestSignMultipleVerifyAggregateMinSig
=== RUN   TestBatchUncompressMinSig
=== PAUSE TestBatchUncompressMinSig
=== RUN   TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== PAUSE TestSignVerifyAggregateValidatesInfinitePubkeyMinSig
=== RUN   TestEmptyMessageMinSig
=== PAUSE TestEmptyMessageMinSig
=== RUN   TestEmptySignatureMinSig
=== PAUSE TestEmptySignatureMinSig
=== RUN   TestMultiScalarP2
=== PAUSE TestMultiScalarP2
=== CONT  TestG1HashToCurve
=== CONT  TestEmptySignatureMinPk
=== CONT  TestSignVerifyAggregateMinSig
=== CONT  TestSignVerifyAugMinPk
SIGSEGV: segmentation violation
PC=0x4e19e9 m=5 sigcode=2 addr=0x4e2a80
signal arrived during cgo execution

goroutine 28 gp=0xc00014a380 m=5 mp=0xc00004d808 [syscall]:
runtime.cgocall(0x4bcf50, 0xc000141c60)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000141c38 sp=0xc000141c00 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc00019c020, 0xc00019c000, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc000141c60 sp=0xc000141c38 pc=0x4ac4a5
github.com/supranational/blst/bindings/go.KeyGen({0xc00019c000, 0x20, 0x0?}, {0x0, 0x0, 0x18?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:233 +0x88 fp=0xc000141ca0 sp=0xc000141c60 pc=0x4af8c8
github.com/supranational/blst/bindings/go.genRandomKeyMinSig()
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:481 +0x52 fp=0xc000141ce8 sp=0xc000141ca0 pc=0x4a7cd2
github.com/supranational/blst/bindings/go.generateBatchTestDataUncompressedMinSig(0x1)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:518 +0x22a fp=0xc000141e20 sp=0xc000141ce8 pc=0x4a862a
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinSig(0xc0001469c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:204 +0x54 fp=0xc000141f70 sp=0xc000141e20 pc=0x4a3034
testing.tRunner(0xc0001469c0, 0x24f050)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000141fc0 sp=0xc000141f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000141fe0 sp=0xc000141fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000141fe8 sp=0xc000141fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 1 gp=0xc0000061c0 m=nil [chan receive]:
runtime.gopark(0x3a6936ba?, 0xc00005b960?, 0x76?, 0x1c?, 0xc00005b978?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00005b928 sp=0xc00005b908 pc=0x3a056e
runtime.chanrecv(0xc00006e0e0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00005b9a0 sp=0xc00005b928 pc=0x36c5ff
runtime.chanrecv1(0xc0000242a0?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00005b9c8 sp=0xc00005b9a0 pc=0x36c232
testing.tRunner.func1()
	/usr/local/go/src/testing/testing.go:1650 +0x4ab fp=0xc00005bb60 sp=0xc00005b9c8 pc=0x43fceb
testing.tRunner(0xc00010e4e0, 0xc00005bc70)
	/usr/local/go/src/testing/testing.go:1695 +0x134 fp=0xc00005bbb0 sp=0xc00005bb60 pc=0x43f7b4
testing.runTests(0xc0000120d8, {0x50cce0, 0x1c, 0x1c}, {0x1?, 0x42934e?, 0x510920?})
	/usr/local/go/src/testing/testing.go:2159 +0x445 fp=0xc00005bca0 sp=0xc00005bbb0 pc=0x442625
testing.(*M).Run(0xc00010a0a0)
	/usr/local/go/src/testing/testing.go:2027 +0x68b fp=0xc00005bed0 sp=0xc00005bca0 pc=0x44102b
main.main()
	_testmain.go:133 +0x16c fp=0xc00005bf50 sp=0xc00005bed0 pc=0x4bc92c
runtime.main()
	/usr/local/go/src/runtime/proc.go:271 +0x28b fp=0xc00005bfe0 sp=0xc00005bf50 pc=0x3a012b
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005bfe8 sp=0xc00005bfe0 pc=0x3d4ba1

goroutine 2 gp=0xc000006c40 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000046fa8 sp=0xc000046f88 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc000046fe0 sp=0xc000046fa8 pc=0x3a03e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000046fe8 sp=0xc000046fe0 pc=0x3d4ba1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007180 m=nil [GC sweep wait]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000047780 sp=0xc000047760 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc00006e000)
	/usr/local/go/src/runtime/mgcsweep.go:278 +0x94 fp=0xc0000477c8 sp=0xc000047780 pc=0x38b3b4
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc0000477e0 sp=0xc0000477c8 pc=0x37fde5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000477e8 sp=0xc0000477e0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007340 m=nil [GC scavenge wait]:
runtime.gopark(0xc00006e000?, 0x27b188?, 0x1?, 0x0?, 0xc000007340?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000047f78 sp=0xc000047f58 pc=0x3a056e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x510a40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc000047fa8 sp=0xc000047f78 pc=0x388dc9
runtime.bgscavenge(0xc00006e000)
	/usr/local/go/src/runtime/mgcscavenge.go:653 +0x3c fp=0xc000047fc8 sp=0xc000047fa8 pc=0x38933c
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc000047fe0 sp=0xc000047fc8 pc=0x37fd85
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000047fe8 sp=0xc000047fe0 pc=0x3d4ba1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 5 gp=0xc000007c00 m=nil [finalizer wait]:
runtime.gopark(0xc000046648?, 0x373b05?, 0xa8?, 0x1?, 0xc0000061c0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000046620 sp=0xc000046600 pc=0x3a056e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc0000467e0 sp=0xc000046620 pc=0x37ee27
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000467e8 sp=0xc0000467e0 pc=0x3d4ba1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc000007dc0 m=nil [runnable]:
runtime.gcTrigger.test({0x0?, 0x0?, 0x0?})
	/usr/local/go/src/runtime/mgc.go:568 +0xdc fp=0xc00005c870 sp=0xc00005c868 pc=0x38017c
runtime.mallocgc(0x110, 0x22bf40, 0x1)
	/usr/local/go/src/runtime/malloc.go:1307 +0x805 fp=0xc00005c8f8 sp=0xc00005c870 pc=0x3738c5
runtime.newobject(...)
	/usr/local/go/src/runtime/malloc.go:1390
runtime.mapassign_faststr(0x2195c0, 0xc00007eb10, {0x4fe300, 0x1})
	/usr/local/go/src/runtime/map_faststr.go:221 +0xa5 fp=0xc00005c968 sp=0xc00005c8f8 pc=0x378fc5
reflect.mapassign_faststr0(0x2195c0, 0x5c9c0?, {0x4fe300?, 0xc000029140?}, 0xc000029140)
	/usr/local/go/src/runtime/map.go:1371 +0x25 fp=0xc00005c998 sp=0xc00005c968 pc=0x3cf305
reflect.mapassign_faststr(0x2170a0?, 0xc000029140?, {0x4fe300, 0x1}, 0x19?)
	/usr/local/go/src/reflect/value.go:3886 +0xa9 fp=0xc00005c9d0 sp=0xc00005c998 pc=0x415f69
reflect.Value.SetMapIndex({0x2195c0?, 0xc00004a170?, 0x21ce60?}, {0x211120, 0xc000029160, 0x198}, {0x2170a0, 0xc000029140, 0x194})
	/usr/local/go/src/reflect/value.go:2467 +0x225 fp=0xc00005ca58 sp=0xc00005c9d0 pc=0x4148a5
encoding/json.(*decodeState).object(0xc000178000, {0x20f4c0?, 0xc00004a170?, 0x380156?})
	/usr/local/go/src/encoding/json/decode.go:799 +0x1385 fp=0xc00005cd10 sp=0xc00005ca58 pc=0x44dde5
encoding/json.(*decodeState).value(0xc000178000, {0x20f4c0?, 0xc00004a170?, 0x5113c0?})
	/usr/local/go/src/encoding/json/decode.go:374 +0x3e fp=0xc00005cd80 sp=0xc00005cd10 pc=0x44bb5e
encoding/json.(*decodeState).unmarshal(0xc000178000, {0x20f4c0?, 0xc00004a170?})
	/usr/local/go/src/encoding/json/decode.go:181 +0x11e fp=0xc00005cdf8 sp=0xc00005cd80 pc=0x44b4fe
encoding/json.Unmarshal({0xc00016c000, 0x1864, 0x1b00}, {0x20f4c0, 0xc00004a170})
	/usr/local/go/src/encoding/json/decode.go:108 +0xf9 fp=0xc00005ce30 sp=0xc00005cdf8 pc=0x44b0b9
github.com/supranational/blst/bindings/go.jsonG1HashToCurve(0xc00010e680, {0x24d7d2, 0x3d})
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:51 +0x18e fp=0xc00005cf48 sp=0xc00005ce30 pc=0x4955ae
github.com/supranational/blst/bindings/go.TestG1HashToCurve(0xc00010e680)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:87 +0x2e fp=0xc00005cf70 sp=0xc00005cf48 pc=0x495a4e
testing.tRunner(0xc00010e680, 0x24eff0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00005cfc0 sp=0xc00005cf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00005cfe0 sp=0xc00005cfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005cfe8 sp=0xc00005cfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 7 gp=0xc000130000 m=nil [runnable]:
runtime.gopark(0xc000108cb8?, 0xc000070000?, 0x0?, 0x0?, 0xc00005de60?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00005de10 sp=0xc00005ddf0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00005de88 sp=0xc00005de10 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00005deb0 sp=0xc00005de88 pc=0x36c232
testing.(*T).Parallel(0xc00010e820)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00005df48 sp=0xc00005deb0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestG2HashToCurve(0xc00010e820)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:170 +0x18 fp=0xc00005df70 sp=0xc00005df48 pc=0x496678
testing.tRunner(0xc00010e820, 0x24eff8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00005dfc0 sp=0xc00005df70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00005dfe0 sp=0xc00005dfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00005dfe8 sp=0xc00005dfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 8 gp=0xc0001301c0 m=nil [runnable]:
runtime.gopark(0xc000108d88?, 0xc000070000?, 0x0?, 0x0?, 0xc000056e60?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000056e10 sp=0xc000056df0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000056e88 sp=0xc000056e10 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000056eb0 sp=0xc000056e88 pc=0x36c232
testing.(*T).Parallel(0xc00010e9c0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000056f48 sp=0xc000056eb0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestExpandMessageXmd(0xc00010e9c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_htoc_test.go:224 +0x18 fp=0xc000056f70 sp=0xc000056f48 pc=0x496cd8
testing.tRunner(0xc00010e9c0, 0x24efe8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000056fc0 sp=0xc000056f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000056fe0 sp=0xc000056fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000056fe8 sp=0xc000056fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 9 gp=0xc000130380 m=nil [runnable]:
runtime.gopark(0xc000108e58?, 0xc000070000?, 0x0?, 0x0?, 0xc000057b50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000057b00 sp=0xc000057ae0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000057b78 sp=0xc000057b00 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000057ba0 sp=0xc000057b78 pc=0x36c232
testing.(*T).Parallel(0xc00010eb60)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000057c38 sp=0xc000057ba0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMillerLoopN(0xc00010eb60)
	/home/vtamara/comp/go/blst/bindings/go/blst_miller_loop_test.go:9 +0x2a fp=0xc000057f70 sp=0xc000057c38 pc=0x496d4a
testing.tRunner(0xc00010eb60, 0x24f010)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000057fc0 sp=0xc000057f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000057fe0 sp=0xc000057fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000057fe8 sp=0xc000057fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 10 gp=0xc000130540 m=nil [runnable]:
runtime.gopark(0xc000108f28?, 0xc000070000?, 0x0?, 0x0?, 0xc000058e58?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000058e08 sp=0xc000058de8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000058e80 sp=0xc000058e08 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000058ea8 sp=0xc000058e80 pc=0x36c232
testing.(*T).Parallel(0xc00010ed00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000058f40 sp=0xc000058ea8 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestInfinityMinPk(0xc00010ed00?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:32 +0x13 fp=0xc000058f70 sp=0xc000058f40 pc=0x497393
testing.tRunner(0xc00010ed00, 0x24f000)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000058fc0 sp=0xc000058f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000058fe0 sp=0xc000058fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000058fe8 sp=0xc000058fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 11 gp=0xc000130700 m=nil [runnable]:
runtime.gopark(0xc000108ff8?, 0xc000070000?, 0x0?, 0x0?, 0xc000059dc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000059d78 sp=0xc000059d58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000059df0 sp=0xc000059d78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000059e18 sp=0xc000059df0 pc=0x36c232
testing.(*T).Parallel(0xc00010eea0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000059eb0 sp=0xc000059e18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSerdesMinPk(0xc00010eea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:39 +0x35 fp=0xc000059f70 sp=0xc000059eb0 pc=0x497435
testing.tRunner(0xc00010eea0, 0x24f028)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000059fc0 sp=0xc000059f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000059fe0 sp=0xc000059fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000059fe8 sp=0xc000059fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 12 gp=0xc0001308c0 m=nil [runnable]:
runtime.gopark(0xc0001090c8?, 0xc000070000?, 0x0?, 0x0?, 0xc000138a10?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc0001389c0 sp=0xc0001389a0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000138a38 sp=0xc0001389c0 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000138a60 sp=0xc000138a38 pc=0x36c232
testing.(*T).Parallel(0xc00010f040)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000138af8 sp=0xc000138a60 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyMinPk(0xc00010f040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:85 +0x2a fp=0xc000138f70 sp=0xc000138af8 pc=0x4978ca
testing.tRunner(0xc00010f040, 0x24f088)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000138fc0 sp=0xc000138f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000138fe0 sp=0xc000138fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000138fe8 sp=0xc000138fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 13 gp=0xc000130a80 m=7 mp=0xc000180008 [syscall]:
runtime.cgocall(0x4bcf50, 0xc000139df0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000139dc8 sp=0xc000139d90 pc=0x36a9ab
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc000206040, 0xc000206020, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc000139df0 sp=0xc000139dc8 pc=0x4ac4a5
github.com/supranational/blst/bindings/go.KeyGen({0xc000206020, 0x20, 0xc172e65345090bb5?}, {0x0, 0x0, 0x211120?})
	/home/vtamara/comp/go/blst/bindings/go/blst.go:233 +0x88 fp=0xc000139e30 sp=0xc000139df0 pc=0x4af8c8
github.com/supranational/blst/bindings/go.genRandomKeyMinPk()
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:477 +0x52 fp=0xc000139e78 sp=0xc000139e30 pc=0x49d9d2
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinPk(0xc00010f1e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:161 +0x2c fp=0xc000139f70 sp=0xc000139e78 pc=0x4985cc
testing.tRunner(0xc00010f1e0, 0x24f068)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000139fc0 sp=0xc000139f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000139fe0 sp=0xc000139fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000139fe8 sp=0xc000139fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 14 gp=0xc000130c40 m=nil [runnable]:
runtime.gopark(0xc000109268?, 0xc000070000?, 0x0?, 0x0?, 0xc00013ade0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013ad90 sp=0xc00013ad70 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013ae08 sp=0xc00013ad90 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013ae30 sp=0xc00013ae08 pc=0x36c232
testing.(*T).Parallel(0xc00010f380)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013aec8 sp=0xc00013ae30 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinPk(0xc00010f380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:180 +0x27 fp=0xc00013af70 sp=0xc00013aec8 pc=0x4989c7
testing.tRunner(0xc00010f380, 0x24f078)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013afc0 sp=0xc00013af70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013afe0 sp=0xc00013afc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013afe8 sp=0xc00013afe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 15 gp=0xc000130e00 m=nil [runnable]:
runtime.gopark(0xc000109338?, 0xc000070000?, 0x0?, 0x0?, 0xc00013bd38?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013bce8 sp=0xc00013bcc8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013bd60 sp=0xc00013bce8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013bd88 sp=0xc00013bd60 pc=0x36c232
testing.(*T).Parallel(0xc00010f520)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013be20 sp=0xc00013bd88 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateMinPk(0xc00010f520)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:197 +0x2a fp=0xc00013bf70 sp=0xc00013be20 pc=0x498d0a
testing.tRunner(0xc00010f520, 0x24f048)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013bfc0 sp=0xc00013bf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013bfe0 sp=0xc00013bfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013bfe8 sp=0xc00013bfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 16 gp=0xc000130fc0 m=nil [runnable]:
runtime.gopark(0xc000109408?, 0xc000070000?, 0x0?, 0x0?, 0xc000134ac0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000134a70 sp=0xc000134a50 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000134ae8 sp=0xc000134a70 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000134b10 sp=0xc000134ae8 pc=0x36c232
testing.(*T).Parallel(0xc00010f6c0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000134ba8 sp=0xc000134b10 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinPk(0xc00010f6c0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:251 +0x2a fp=0xc000134f70 sp=0xc000134ba8 pc=0x49960a
testing.tRunner(0xc00010f6c0, 0x24f038)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000134fc0 sp=0xc000134f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000134fe0 sp=0xc000134fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000134fe8 sp=0xc000134fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 18 gp=0xc000131180 m=nil [runnable]:
runtime.gopark(0xc0001094d8?, 0xc000070000?, 0x0?, 0x0?, 0xc000135cf0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000135ca0 sp=0xc000135c80 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000135d18 sp=0xc000135ca0 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000135d40 sp=0xc000135d18 pc=0x36c232
testing.(*T).Parallel(0xc00010f860)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000135dd8 sp=0xc000135d40 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestBatchUncompressMinPk(0xc00010f860)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:331 +0x2a fp=0xc000135f70 sp=0xc000135dd8 pc=0x49a58a
testing.tRunner(0xc00010f860, 0x24efb8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000135fc0 sp=0xc000135f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000135fe0 sp=0xc000135fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000135fe8 sp=0xc000135fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 19 gp=0xc000131340 m=nil [runnable]:
runtime.gopark(0xc0001095a8?, 0xc000070000?, 0x0?, 0x0?, 0xc000136d70?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000136d20 sp=0xc000136d00 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000136d98 sp=0xc000136d20 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000136dc0 sp=0xc000136d98 pc=0x36c232
testing.(*T).Parallel(0xc00010fa00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000136e58 sp=0xc000136dc0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinPk(0xc00010fa00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:563 +0x2a fp=0xc000136f70 sp=0xc000136e58 pc=0x49ed6a
testing.tRunner(0xc00010fa00, 0x24f058)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000136fc0 sp=0xc000136f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000136fe0 sp=0xc000136fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000136fe8 sp=0xc000136fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 20 gp=0xc000131500 m=nil [runnable]:
runtime.gopark(0xc000109678?, 0xc000070000?, 0x0?, 0x0?, 0xc000137cc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000137c78 sp=0xc000137c58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000137cf0 sp=0xc000137c78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000137d18 sp=0xc000137cf0 pc=0x36c232
testing.(*T).Parallel(0xc00010fba0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000137db0 sp=0xc000137d18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptyMessageMinPk(0xc00010fba0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:609 +0x2a fp=0xc000137f70 sp=0xc000137db0 pc=0x49f36a
testing.tRunner(0xc00010fba0, 0x24efc8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000137fc0 sp=0xc000137f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000137fe0 sp=0xc000137fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000137fe8 sp=0xc000137fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 21 gp=0xc0001316c0 m=nil [runnable]:
runtime.gcTrigger.test({0x0?, 0x0?, 0x0?})
	/usr/local/go/src/runtime/mgc.go:568 +0xdc fp=0xc000142b88 sp=0xc000142b80 pc=0x38017c
runtime.mallocgc(0x60, 0x2369e0, 0x1)
	/usr/local/go/src/runtime/malloc.go:1307 +0x805 fp=0xc000142c10 sp=0xc000142b88 pc=0x3738c5
runtime.newobject(0x2c7a65548?)
	/usr/local/go/src/runtime/malloc.go:1390 +0x25 fp=0xc000142c38 sp=0xc000142c10 pc=0x373b05
runtime.makechan(0x0?, 0x1)
	/usr/local/go/src/runtime/chan.go:106 +0xcc fp=0xc000142c78 sp=0xc000142c38 pc=0x36b3ec
github.com/supranational/blst/bindings/go.coreAggregateVerifyPkInG1(0xc000142d90, 0x1, 0xc00009e000, 0x0, {0xc000096030, 0x1, 0x1}, {0x4f4780, 0x2b, 0x2b}, ...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:645 +0xe5 fp=0xc000142d20 sp=0xc000142c78 pc=0x4b10c5
github.com/supranational/blst/bindings/go.(*_Ctype_struct___5).AggregateVerifyCompressed(0x43f28f?, {0x0?, 0x34b5e8?, 0x29a3ce?}, 0x1, {0xc000096018, 0x1, 0x1}, 0x0, {0xc000096030, ...}, ...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:615 +0x1bb fp=0xc000142dc0 sp=0xc000142d20 pc=0x4b0d1b
github.com/supranational/blst/bindings/go.(*_Ctype_struct___5).VerifyCompressed(...)
	/home/vtamara/comp/go/blst/bindings/go/blst.go:530
github.com/supranational/blst/bindings/go.TestEmptySignatureMinPk(0xc00010fd40)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:632 +0x2be fp=0xc000142f70 sp=0xc000142dc0 pc=0x49f95e
testing.tRunner(0xc00010fd40, 0x24efd8)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000142fc0 sp=0xc000142f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000142fe0 sp=0xc000142fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000142fe8 sp=0xc000142fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 22 gp=0xc000131880 m=nil [runnable]:
runtime.gopark(0xc000109818?, 0xc000070000?, 0x0?, 0x0?, 0xc000143de8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000143d98 sp=0xc000143d78 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000143e10 sp=0xc000143d98 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000143e38 sp=0xc000143e10 pc=0x36c232
testing.(*T).Parallel(0xc000146000)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000143ed0 sp=0xc000143e38 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMultiScalarP1(0xc000146000)
	/home/vtamara/comp/go/blst/bindings/go/blst_minpk_test.go:638 +0x27 fp=0xc000143f70 sp=0xc000143ed0 pc=0x49f9e7
testing.tRunner(0xc000146000, 0x24f018)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000143fc0 sp=0xc000143f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000143fe0 sp=0xc000143fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000143fe8 sp=0xc000143fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 23 gp=0xc000131a40 m=nil [runnable]:
runtime.gopark(0xc0001098e8?, 0xc000070000?, 0x0?, 0x0?, 0xc000144e68?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000144e18 sp=0xc000144df8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000144e90 sp=0xc000144e18 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000144eb8 sp=0xc000144e90 pc=0x36c232
testing.(*T).Parallel(0xc0001461a0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000144f50 sp=0xc000144eb8 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestInfinityMinSig(0xc0001461a0?)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:36 +0x13 fp=0xc000144f70 sp=0xc000144f50 pc=0x4a16b3
testing.tRunner(0xc0001461a0, 0x24f008)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000144fc0 sp=0xc000144f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000144fe0 sp=0xc000144fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000144fe8 sp=0xc000144fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 24 gp=0xc000131c00 m=nil [runnable]:
runtime.gopark(0xc0001099b8?, 0xc000070000?, 0x0?, 0x0?, 0xc000145dc8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000145d78 sp=0xc000145d58 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000145df0 sp=0xc000145d78 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000145e18 sp=0xc000145df0 pc=0x36c232
testing.(*T).Parallel(0xc000146340)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000145eb0 sp=0xc000145e18 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSerdesMinSig(0xc000146340)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:43 +0x35 fp=0xc000145f70 sp=0xc000145eb0 pc=0x4a1735
testing.tRunner(0xc000146340, 0x24f030)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000145fc0 sp=0xc000145f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000145fe0 sp=0xc000145fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000145fe8 sp=0xc000145fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 25 gp=0xc000131dc0 m=nil [runnable]:
runtime.gopark(0xc000109a88?, 0xc000070000?, 0x0?, 0x0?, 0xc00013eb90?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013eb40 sp=0xc00013eb20 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013ebb8 sp=0xc00013eb40 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013ebe0 sp=0xc00013ebb8 pc=0x36c232
testing.(*T).Parallel(0xc0001464e0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013ec78 sp=0xc00013ebe0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyMinSig(0xc0001464e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:89 +0x2a fp=0xc00013ef70 sp=0xc00013ec78 pc=0x4a1bca
testing.tRunner(0xc0001464e0, 0x24f090)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013efc0 sp=0xc00013ef70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013efe0 sp=0xc00013efc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013efe8 sp=0xc00013efe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 26 gp=0xc00014a000 m=nil [runnable]:
runtime.gopark(0xc000109b58?, 0xc000070000?, 0x0?, 0x0?, 0xc00013fd90?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00013fd40 sp=0xc00013fd20 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00013fdb8 sp=0xc00013fd40 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00013fde0 sp=0xc00013fdb8 pc=0x36c232
testing.(*T).Parallel(0xc000146680)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00013fe78 sp=0xc00013fde0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAugMinSig(0xc000146680)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:164 +0x27 fp=0xc00013ff70 sp=0xc00013fe78 pc=0x4a28c7
testing.tRunner(0xc000146680, 0x24f070)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00013ffc0 sp=0xc00013ff70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00013ffe0 sp=0xc00013ffc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00013ffe8 sp=0xc00013ffe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 27 gp=0xc00014a1c0 m=nil [runnable]:
runtime.gopark(0xc000109c28?, 0xc000070000?, 0x0?, 0x0?, 0xc000140de0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000140d90 sp=0xc000140d70 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000140e08 sp=0xc000140d90 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000140e30 sp=0xc000140e08 pc=0x36c232
testing.(*T).Parallel(0xc000146820)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000140ec8 sp=0xc000140e30 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyEncodeMinSig(0xc000146820)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:184 +0x27 fp=0xc000140f70 sp=0xc000140ec8 pc=0x4a2cc7
testing.tRunner(0xc000146820, 0x24f080)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000140fc0 sp=0xc000140f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000140fe0 sp=0xc000140fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000140fe8 sp=0xc000140fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 29 gp=0xc00014a540 m=nil [runnable]:
runtime.gopark(0xc000109dc8?, 0xc000070000?, 0x0?, 0x0?, 0xc000150b80?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000150b30 sp=0xc000150b10 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000150ba8 sp=0xc000150b30 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000150bd0 sp=0xc000150ba8 pc=0x36c232
testing.(*T).Parallel(0xc000146b60)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000150c68 sp=0xc000150bd0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignMultipleVerifyAggregateMinSig(0xc000146b60)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:255 +0x2a fp=0xc000150f70 sp=0xc000150c68 pc=0x4a390a
testing.tRunner(0xc000146b60, 0x24f040)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000150fc0 sp=0xc000150f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000150fe0 sp=0xc000150fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000150fe8 sp=0xc000150fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 30 gp=0xc00014a700 m=nil [runnable]:
runtime.gopark(0xc000109e98?, 0xc000070000?, 0x0?, 0x0?, 0xc000151d50?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000151d00 sp=0xc000151ce0 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000151d78 sp=0xc000151d00 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000151da0 sp=0xc000151d78 pc=0x36c232
testing.(*T).Parallel(0xc000146d00)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000151e38 sp=0xc000151da0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestBatchUncompressMinSig(0xc000146d00)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:335 +0x2a fp=0xc000151f70 sp=0xc000151e38 pc=0x4a488a
testing.tRunner(0xc000146d00, 0x24efc0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000151fc0 sp=0xc000151f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000151fe0 sp=0xc000151fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000151fe8 sp=0xc000151fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 31 gp=0xc00014a8c0 m=nil [runnable]:
runtime.gopark(0xc000154088?, 0xc000070000?, 0x0?, 0x0?, 0xc000152d70?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000152d20 sp=0xc000152d00 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000152d98 sp=0xc000152d20 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000152dc0 sp=0xc000152d98 pc=0x36c232
testing.(*T).Parallel(0xc000146ea0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000152e58 sp=0xc000152dc0 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestSignVerifyAggregateValidatesInfinitePubkeyMinSig(0xc000146ea0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:567 +0x2a fp=0xc000152f70 sp=0xc000152e58 pc=0x4a906a
testing.tRunner(0xc000146ea0, 0x24f060)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000152fc0 sp=0xc000152f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000152fe0 sp=0xc000152fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000152fe8 sp=0xc000152fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 32 gp=0xc00014aa80 m=nil [runnable]:
runtime.gopark(0xc000154158?, 0xc000070000?, 0x0?, 0x0?, 0xc000153d28?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000153cd8 sp=0xc000153cb8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc000153d50 sp=0xc000153cd8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc000153d78 sp=0xc000153d50 pc=0x36c232
testing.(*T).Parallel(0xc000147040)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc000153e10 sp=0xc000153d78 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptyMessageMinSig(0xc000147040)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:613 +0x2a fp=0xc000153f70 sp=0xc000153e10 pc=0x4a966a
testing.tRunner(0xc000147040, 0x24efd0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc000153fc0 sp=0xc000153f70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc000153fe0 sp=0xc000153fc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000153fe8 sp=0xc000153fe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 33 gp=0xc00014ac40 m=nil [runnable]:
runtime.gopark(0xc000154228?, 0xc000070000?, 0x0?, 0x0?, 0xc00014cd38?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00014cce8 sp=0xc00014ccc8 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00014cd60 sp=0xc00014cce8 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00014cd88 sp=0xc00014cd60 pc=0x36c232
testing.(*T).Parallel(0xc0001471e0)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00014ce20 sp=0xc00014cd88 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestEmptySignatureMinSig(0xc0001471e0)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:628 +0x2a fp=0xc00014cf70 sp=0xc00014ce20 pc=0x4a99ca
testing.tRunner(0xc0001471e0, 0x24efe0)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00014cfc0 sp=0xc00014cf70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00014cfe0 sp=0xc00014cfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00014cfe8 sp=0xc00014cfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

goroutine 34 gp=0xc00014ae00 m=nil [runnable]:
runtime.gopark(0xc0001542f8?, 0xc000070000?, 0x0?, 0x0?, 0xc00014dde8?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00014dd98 sp=0xc00014dd78 pc=0x3a056e
runtime.chanrecv(0xc0000242a0, 0x0, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00014de10 sp=0xc00014dd98 pc=0x36c5ff
runtime.chanrecv1(0x510700?, 0x211120?)
	/usr/local/go/src/runtime/chan.go:442 +0x12 fp=0xc00014de38 sp=0xc00014de10 pc=0x36c232
testing.(*T).Parallel(0xc000147380)
	/usr/local/go/src/testing/testing.go:1483 +0x215 fp=0xc00014ded0 sp=0xc00014de38 pc=0x43f4d5
github.com/supranational/blst/bindings/go.TestMultiScalarP2(0xc000147380)
	/home/vtamara/comp/go/blst/bindings/go/blst_minsig_test.go:642 +0x27 fp=0xc00014df70 sp=0xc00014ded0 pc=0x4a9ce7
testing.tRunner(0xc000147380, 0x24f020)
	/usr/local/go/src/testing/testing.go:1689 +0xfb fp=0xc00014dfc0 sp=0xc00014df70 pc=0x43f77b
testing.(*T).Run.gowrap1()
	/usr/local/go/src/testing/testing.go:1742 +0x25 fp=0xc00014dfe0 sp=0xc00014dfc0 pc=0x4407a5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00014dfe8 sp=0xc00014dfe0 pc=0x3d4ba1
created by testing.(*T).Run in goroutine 1
	/usr/local/go/src/testing/testing.go:1742 +0x390

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x2f0ac8848
rbp    0x4e2a80
rsp    0x2f0ac8700
r8     0x510e 
```

4.4 ANR output

```
SIGSEGV: segmentation violation
PC=0x24c04e9 m=0 sigcode=2 addr=0x24c1580
signal arrived during cgo execution

goroutine 1 gp=0xc000006380 m=0 mp=0x342aea0 [syscall, locked to thread]:
runtime.cgocall(0x24a8e90, 0xc000ebfbe0)
	/usr/local/go/src/runtime/cgocall.go:157 +0x4b fp=0xc000ebfbb8 sp=0xc000ebfb80 pc=0x14bf7eb
github.com/supranational/blst/bindings/go._Cfunc_blst_keygen(0xc000885900, 0xc0008858e0, 0x20, 0x0, 0x0)
	_cgo_gotypes.go:467 +0x45 fp=0xc000ebfbe0 sp=0xc000ebfbb8 pc=0x1a70145
github.com/supranational/blst/bindings/go.KeyGen({0xc0008858e0, 0x20, 0xc00088eb28?}, {0x0, 0x0, 0xc00088eb10?})
	/home/vtamara/go/pkg/mod/github.com/supranational/blst@v0.3.11/bindings/go/blst.go:225 +0x95 fp=0xc000ebfc20 sp=0xc000ebfbe0 pc=0x1a732b5
github.com/ava-labs/avalanchego/utils/crypto/bls.NewSecretKey()
	/home/vtamara/go/pkg/mod/github.com/vtamara/avalanchego@v1.11.1-0.20240305234246-686623b8073f/utils/crypto/bls/secret.go:36 +0x52 fp=0xc000ebfc68 sp=0xc000ebfc20 pc=0x1a7deb2
github.com/ava-labs/coreth/utils.TestSnowContext()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/utils/snow.go:15 +0x17 fp=0xc000ebfcc8 sp=0xc000ebfc68 pc=0x1baf937
github.com/ava-labs/coreth/params.init()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/params/config.go:67 +0x295 fp=0xc000ebfe20 sp=0xc000ebfcc8 pc=0x1bdf5b5
runtime.doInit1(0x25901d0)
	/usr/local/go/src/runtime/proc.go:7172 +0xd7 fp=0xc000ebff50 sp=0xc000ebfe20 pc=0x1505ad7
runtime.doInit(...)
	/usr/local/go/src/runtime/proc.go:7139
runtime.main()
	/usr/local/go/src/runtime/proc.go:253 +0x345 fp=0xc000ebffe0 sp=0xc000ebff50 pc=0x14f7585
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000ebffe8 sp=0xc000ebffe0 pc=0x152f7c1

goroutine 2 gp=0xc000006e00 m=nil [force gc (idle)]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000068fa8 sp=0xc000068f88 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.forcegchelper()
	/usr/local/go/src/runtime/proc.go:326 +0xa5 fp=0xc000068fe0 sp=0xc000068fa8 pc=0x14f7785
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000068fe8 sp=0xc000068fe0 pc=0x152f7c1
created by runtime.init.6 in goroutine 1
	/usr/local/go/src/runtime/proc.go:314 +0x1a

goroutine 3 gp=0xc000007340 m=nil [GC sweep wait]:
runtime.gopark(0x1?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000069780 sp=0xc000069760 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.bgsweep(0xc000090000)
	/usr/local/go/src/runtime/mgcsweep.go:318 +0xdf fp=0xc0000697c8 sp=0xc000069780 pc=0x14e1a3f
runtime.gcenable.gowrap1()
	/usr/local/go/src/runtime/mgc.go:203 +0x25 fp=0xc0000697e0 sp=0xc0000697c8 pc=0x14d6385
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000697e8 sp=0xc0000697e0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:203 +0x66

goroutine 4 gp=0xc000007500 m=nil [GC scavenge wait]:
runtime.gopark(0x10000?, 0x907bd8?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000069f78 sp=0xc000069f58 pc=0x14f790e
runtime.goparkunlock(...)
	/usr/local/go/src/runtime/proc.go:408
runtime.(*scavengerState).park(0x3428c40)
	/usr/local/go/src/runtime/mgcscavenge.go:425 +0x49 fp=0xc000069fa8 sp=0xc000069f78 pc=0x14df409
runtime.bgscavenge(0xc000090000)
	/usr/local/go/src/runtime/mgcscavenge.go:658 +0x59 fp=0xc000069fc8 sp=0xc000069fa8 pc=0x14df999
runtime.gcenable.gowrap2()
	/usr/local/go/src/runtime/mgc.go:204 +0x25 fp=0xc000069fe0 sp=0xc000069fc8 pc=0x14d6325
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc000069fe8 sp=0xc000069fe0 pc=0x152f7c1
created by runtime.gcenable in goroutine 1
	/usr/local/go/src/runtime/mgc.go:204 +0xa5

goroutine 5 gp=0xc0000ca000 m=nil [finalizer wait]:
runtime.gopark(0xc000068648?, 0x14c98a5?, 0xa8?, 0x1?, 0xc000006380?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000068620 sp=0xc000068600 pc=0x14f790e
runtime.runfinq()
	/usr/local/go/src/runtime/mfinal.go:194 +0x107 fp=0xc0000687e0 sp=0xc000068620 pc=0x14d53c7
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000687e8 sp=0xc0000687e0 pc=0x152f7c1
created by runtime.createfing in goroutine 1
	/usr/local/go/src/runtime/mfinal.go:164 +0x3d

goroutine 6 gp=0xc00025dc00 m=nil [GC worker (idle)]:
runtime.gopark(0xc00006a7b8?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006a750 sp=0xc00006a730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc00006a7e0 sp=0xc00006a750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006a7e8 sp=0xc00006a7e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 7 gp=0xc00025ddc0 m=nil [GC worker (idle)]:
runtime.gopark(0xc00006afb8?, 0x3?, 0xbe?, 0x6e?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006af50 sp=0xc00006af30 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc00006afe0 sp=0xc00006af50 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006afe8 sp=0xc00006afe0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 18 gp=0xc0004e2000 m=nil [GC worker (idle)]:
runtime.gopark(0xc0000647b8?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000064750 sp=0xc000064730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc0000647e0 sp=0xc000064750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0000647e8 sp=0xc0000647e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 34 gp=0xc000102380 m=nil [GC worker (idle)]:
runtime.gopark(0xc0001147b8?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc000114750 sp=0xc000114730 pc=0x14f790e
runtime.gcBgMarkWorker()
	/usr/local/go/src/runtime/mgc.go:1310 +0xe5 fp=0xc0001147e0 sp=0xc000114750 pc=0x14d83e5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc0001147e8 sp=0xc0001147e0 pc=0x152f7c1
created by runtime.gcBgMarkStartWorkers in goroutine 1
	/usr/local/go/src/runtime/mgc.go:1234 +0x1c

goroutine 8 gp=0xc0003c7340 m=nil [chan receive]:
runtime.gopark(0x0?, 0x0?, 0x0?, 0x0?, 0x0?)
	/usr/local/go/src/runtime/proc.go:402 +0xce fp=0xc00006bef8 sp=0xc00006bed8 pc=0x14f790e
runtime.chanrecv(0xc000240300, 0xc00006bfb8, 0x1)
	/usr/local/go/src/runtime/chan.go:583 +0x3bf fp=0xc00006bf70 sp=0xc00006bef8 pc=0x14c1dff
runtime.chanrecv2(0x0?, 0x0?)
	/usr/local/go/src/runtime/chan.go:447 +0x12 fp=0xc00006bf98 sp=0xc00006bf70 pc=0x14c1a32
github.com/ava-labs/coreth/metrics.(*meterArbiter).tick(...)
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:293
github.com/ava-labs/coreth/metrics.NewMeter.gowrap2()
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0x65 fp=0xc00006bfe0 sp=0xc00006bf98 pc=0x1ba41c5
runtime.goexit({})
	/usr/local/go/src/runtime/asm_amd64.s:1695 +0x1 fp=0xc00006bfe8 sp=0xc00006bfe0 pc=0x152f7c1
created by github.com/ava-labs/coreth/metrics.NewMeter in goroutine 1
	/home/vtamara/go/pkg/mod/github.com/vtamara/coreth@v0.13.0-rc.0.0.20240305224921-6c52870ee82f/metrics/meter.go:56 +0xc5

rax    0x6a09e667
rbx    0xbb67ae85
rcx    0x3c6ef372
rdx    0xa54ff53a
rdi    0x87095df7
rsi    0x73bac8168c28
rbp    0x24c1580
rsp    0x73bac8168b20
r8     0x510e527f
r9     0x9b05688c
r10    0x1f83d9ab
r11    0x5be0cd19
r12    0xbdb2e9d2
r13    0x61c9cacd
r14    0x528b379c
r15    0x6a09e667
rip    0x24c04e9
rflags 0x10296
cs     0x2b
fs     0x0
gs     0x0
```

# 5. AMD Ryzen 5 2600 3400.01 MHz (g)

## 5.1 dmesg output

```
cpu0 at mainbus0: apid 0 (boot processor)
cpu0: AMD Ryzen 5 2600 Six-Core Processor, 3400.01 MHz, 17-08-02, patch 08008206
cpu0: FPU,VME,DE,PSE,TSC,MSR,PAE,MCE,CX8,APIC,SEP,MTRR,PGE,MCA,CMOV,PAT,PSE36,CFLUSH,MMX,FXSR,SSE,SSE2,HTT,SSE3,PCLMUL,MWAIT,SSSE3,FMA3,CX16,SSE4.1,SSE4.2,MOVBE,POPCNT,AES,XSAVE,AVX,F16C,RDRAND,NXE,MMXX,FFXSR,PAGE1GB,RDTSCP,LONG,LAHF,CMPLEG,SVM,EAPICSP,AMCR8,ABM,SSE4A,MASSE,3DNOWP,OSVW,SKINIT,TCE,TOPEXT,CPCTR,DBKP,PCTRL3,MWAITX,HWPSTATE,ITSC,FSGSBASE,BMI1,AVX2,SMEP,BMI2,RDSEED,ADX,SMAP,CLFLUSHOPT,SHA,IBPB,XSAVEOPT,XSAVEC,XGETBV1,XSAVES
cpu0: 32KB 64b/line 8-way D-cache, 64KB 64b/line 4-way I-cache, 512KB 64b/line 8-way L2 cache, 8MB 64b/line 16-way L3 cache
cpu0: smt 0, core 0, package 0
cpu0: apic clock running at 100MHz
cpu0: mwait min=64, max=64, C-substates=1.1, IBE
acpicpu0 at acpi0: C2(0@400 io@0x414), C1(0@1 mwait), PSS
cpu0: 3400 MHz: speeds: 3400 2800 1550 MHz
```

## 5.2 Non-portable tests

All passing, like in [3.2](https://github.com/vtamara/blst/wiki/Segmentation-fault-in-some-machines-and-not-in-others-using-OpenBSD-adJ74#31-dmesg)

## 5.3 Portable tests

All passing, like in [3.3](https://github.com/vtamara/blst/wiki/Segmentation-fault-in-some-machines-and-not-in-others-using-OpenBSD-adJ74#32-tests-non-portable)

## 5.4 ANR output

Corect like in [3.4](https://github.com/vtamara/blst/wiki/Segmentation-fault-in-some-machines-and-not-in-others-using-OpenBSD-adJ74#34-anr-output)
