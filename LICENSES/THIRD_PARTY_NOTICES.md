# Third-party notices

GuppyScreen-derived application source is covered by GPL-3.0; the complete text is in [GPL-3.0.txt](GPL-3.0.txt). The table identifies separate licenses for vendored components and bundled fonts or icons. These component licenses do not assign one blanket license to this Development repository.

| Component or asset | License | Text or source notice |
| --- | --- | --- |
| LVGL code | MIT | [vendored notice](../lvgl/LICENCE.txt) |
| LVGL drivers | MIT | [vendored notice](../lv_drivers/LICENSE) |
| libhv | BSD 3-Clause | [vendored notice](../libhv/LICENSE) |
| KCP included with libhv | MIT | [vendored notice](../libhv/event/kcp/LICENSE) |
| wepoll included with libhv | BSD-style | [vendored notice](../libhv/event/wepoll/LICENSE) |
| spdlog | MIT | [vendored notice](../spdlog/LICENSE) |
| fmt bundled with spdlog | MIT | [vendored notice](../spdlog/include/spdlog/fmt/bundled/fmt.license.rst) |
| wpa_supplicant client | BSD license | [COPYING](../wpa_supplicant/COPYING) and [README license terms](../wpa_supplicant/README) |
| Montserrat font glyphs in LVGL fonts | SIL Open Font License 1.1 | [OFL text](third-party/Montserrat-OFL-1.1.txt) |
| Font Awesome font glyphs in LVGL fonts | SIL OFL 1.1 for fonts; CC BY 4.0 for icons | [Font Awesome Free license](third-party/FontAwesome-Free-LICENSE.txt) |
| Material Design Icons font data | Pictogrammers Free License (Apache 2.0 for its font and covered icons) | [Pictogrammers license](third-party/Pictogrammers-MaterialDesign-Font-LICENSE.txt) and [Apache 2.0 terms](third-party/Google-Material-Icons-Apache-2.0.txt) |
| Google Material Icons assets | Apache 2.0 | [license](third-party/Google-Material-Icons-Apache-2.0.txt) |
| DejaVu Sans Mono generated font data | Bitstream Vera license; DejaVu changes are public domain | [license](third-party/DejaVu-Bitstream-Vera-LICENSE.txt) |
| Unscii 8 and 16 fonts in LVGL | Public domain for these non-full variants | [upstream notice](https://viznut.fi/unscii/) |

The source tree keeps the original license files beside vendored components. The extra copies here make the font and icon notices easy to include with a binary distribution.
