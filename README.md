# Julius Bairaktaris

M.Sc. in Industrial Engineering and Management from Universität Hamburg.
I work on Qualcomm router support in OpenWrt and the Linux kernel, and on AMD hardware video in FFmpeg.

[LinkedIn](https://www.linkedin.com/in/julius-bairaktaris/) · [julius@bairaktaris.de](mailto:julius@bairaktaris.de)

## Projects

### Routers: OpenWrt on Qualcomm IPQ807x and IPQ60xx

- [New switchdev Ethernet driver](https://github.com/openwrt/openwrt/pull/28166): Wi-Fi interfaces become ports of the switch, and CAKE shapes in hardware. 930 Mbit/s over Wi-Fi takes 6–8 % of four A53 cores, down from about 25 %. [How it works](https://ppenss.github.io/how-it-works/): an interactive model of a frame's way through the chip, down to single registers.
- [PPE hardware flow offload](https://github.com/openwrt/openwrt/pull/24806) (merged): the switch routes, NATs and shapes, driven from nftables and tc. Follow-ups: [multi-queue Ethernet](https://github.com/openwrt/openwrt/pull/25663), which raises software forwarding from 110 to 300 kpps, and [CAKE and Wi-Fi on offloaded flows](https://github.com/openwrt/openwrt/pull/26732).
- [ppe-nss firmware](https://ppenss.github.io/): prebuilt, self-updating images for 66 routers, custom builds on request. Sources: [openwrt-ppe-nss](https://github.com/JuliusBairaktaris/openwrt-ppe-nss), [nss-packages](https://github.com/JuliusBairaktaris/nss-packages), [Qualcommax_NSS_Builder](https://github.com/JuliusBairaktaris/Qualcommax_NSS_Builder).

### Wi-Fi and the Linux kernel

- [ath11k airtime queue limits](https://lore.kernel.org/all/20261128234039.2255455-1-julius@bairaktaris.de/): AQL, airtime fairness and a driver TXQ scheduler. Sender RTT on a slow station drops from 526–587 ms to 42–44 ms at unchanged throughput. Covered by [Phoronix](https://www.phoronix.com/news/ath11k-7x-Lower-Latency).
- [ath11k per-packet CPU cost](https://github.com/openwrt/openwrt/pull/26075): hardware TSO, scatter-gather and a shorter Wi-Fi path. Close to 1 Gbit/s over Wi-Fi takes 14–18 % of four A53 cores, down from 29–42 %.
- [Fixes in mainline Linux](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/log/?qt=author&q=Bairaktaris): segmentation of tunnelled and multicast traffic, ath11k firmware recovery, the mac80211 airtime scheduler, Qualcomm audio, GPU and thermal drivers.

### Video: FFmpeg and AMD AMF

- [AMF filters, decoder and encoder in FFmpeg](https://code.ffmpeg.org/FFmpeg/FFmpeg/pulls?state=all&poster=986): more than 60 commits merged. HDR tone mapping and rotation on the GPU, AMF surfaces mapped to D3D11, green frames in the upscaler fixed, encoder hangs with pre-analysis fixed.
- [40 bug reports and requests for AMD's AMF runtime](https://github.com/GPUOpen-LibrariesAndSDKs/AMF/issues?q=is%3Aissue+author%3AJuliusBairaktaris), found while testing that work on a Radeon.

### Security and performance in OpenWrt

- [pppd](https://github.com/openwrt/openwrt/pull/25537) and [odhcpd](https://github.com/openwrt/openwrt/pull/24558) run without root in a jail (merged).
- [zlib-ng as the system zlib](https://github.com/openwrt/openwrt/pull/25570) (merged): compression at level 6 is 1.7–2.9 times as fast on an A53.

Other work: [more than 60 merged OpenWrt pull requests](https://github.com/openwrt/openwrt/pulls?q=is%3Apr+author%3AJuliusBairaktaris+is%3Amerged), [picoquic](https://github.com/private-octopus/picoquic/pull/2307) (L4S congestion control), [mpv](https://github.com/mpv-player/mpv/pulls?q=is%3Apr+author%3AJuliusBairaktaris) (audio resampler, playback fixes), [GCC patches](https://inbox.sourceware.org/gcc-patches/?q=f%3Ajulius%40bairaktaris.de) (MIPS).

<img src="https://github-stats-extended.vercel.app/api?username=JuliusBairaktaris&show_icons=true&hide_border=true&bg_color=10151C&title_color=C9A24B&text_color=EDEEF0&icon_color=C9A24B">

<img src="https://github-stats-extended.vercel.app/api/top-langs/?username=JuliusBairaktaris&hide_border=true&layout=compact&langs_count=8&card_width=470&bg_color=10151C&title_color=C9A24B&text_color=EDEEF0">
