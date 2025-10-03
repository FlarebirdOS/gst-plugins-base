pkgname=(
    gst-plugins-base
    gst-plugins-base-libs
    )
pkgbase=gst-plugins-base
pkgver=1.27.2
pkgrel=2
pkgdesc="Multimedia graph framework"
arch=('x86_64')
url="https://gstreamer.freedesktop.org/"
license=('LGPL-2.1-or-later')
makedepends=(
    'alsa-lib'
    'glib2-devel'
    'gobject-introspection'
    'graphene'
    "gstreamer>=${pkgver}"
    'iso-codes'
    'libdrm'
    'libglvnd'
    'libgudev'
    'libtheora'
    'libvorbis'
    'libxv'
    'meson'
    'opus'
    'orc'
    'pango'
    'python'
    'wayland'
    'wayland-protocols'
)
source=(https://gstreamer.freedesktop.org/src/gst-plugins-base/${pkgbase}-${pkgver}.tar.xz)
sha256sums=(6f530a0eac4fe3a8e5487c3eea7b1fac307e2a21f056d9b41747818a88be4bf6)

build() {
    cd ${pkgbase}-${pkgver}

    local meson_args=(
        --wrap-mode=nodownload
        -D package-name="GStreamer (Flarebird Linux)"
        -D package-origin="https://flarebirdos.github.io"
        -D tremor=disabled
        -D glib_debug=disabled
        -D tests=disabled
        -D examples=disabled
        -D gl_winsys=wayland,x11
        -D cdparanoia=disabled
        -D libvisual=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package_gst-plugins-base() {
    pkgdesc+=" - base plugins"
    depends=(
        'alsa-lib'
        'cairo'
        'glib2'
        'glibc'
        "gst-plugins-base-libs=${pkgver}-${pkgrel}"
        "gstreamer>=${pkgver}"
        'libogg'
        'libtheora'
        'libvorbis'
        'opus'
        'pango'
    )

    cd ${pkgbase}-${pkgver}

    ${meson_install} ${pkgdir}

    _pick gst-plugins-base-libs ${pkgdir}/usr/include/gstreamer-1.0/gst/{allocators,app,audio,fft,gl,pbutils,riff,rtp,rtsp,sdp,tag,video}
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/libgst{allocators,app,audio,fft,gl,pbutils,riff,rtp,rtsp,sdp,tag,video}-1.0.so*
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-{allocators,app,audio,fft,gl{,-egl,-prototypes,-wayland,-x11},pbutils,riff,rtp,rtsp,sdp,tag,video}-1.0.pc
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/girepository-1.0/Gst{Allocators,App,Audio,GL{,EGL,Wayland,X11},Pbutils,Rtp,Rtsp,Sdp,Tag,Video}-1.0.typelib
    _pick gst-plugins-base-libs ${pkgdir}/usr/share/gir-1.0/Gst{Allocators,App,Audio,GL{,EGL,Wayland,X11},Pbutils,Rtp,Rtsp,Sdp,Tag,Video}-1.0.gir

    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/pkgconfig/gstreamer-plugins-base-1.0.pc
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/include/gst/gl/gstglconfig.h
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstadder.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstapp.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudioconvert.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiomixer.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiorate.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudioresample.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstaudiotestsrc.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstbasedebug.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstcompositor.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstdsd.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstencoding.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstgio.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstopengl.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstoverlaycomposition.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstpbtypes.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstplayback.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstrawparse.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstsubparse.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttcp.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgsttypefindfunctions.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideoconvertscale.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideorate.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvideotestsrc.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstvolume.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstximagesink.so
    _pick gst-plugins-base-libs ${pkgdir}/usr/lib64/gstreamer-1.0/libgstxvimagesink.so

    _pick gst-plugins-base-libs ${pkgdir}/usr/share/locale/*/LC_MESSAGES/gst-plugins-base-1.0.mo

    _pick gst-plugins-base-libs ${pkgdir}/usr/bin/gst-{device-monitor,discoverer,play}-1.0
    _pick gst-plugins-base-libs ${pkgdir}/usr/share/man/man1/gst-{device-monitor,discoverer,play}-1.0.1

    _pick gst-plugins-base-libs ${pkgdir}/usr/share/gst-plugins-base
}

package_gst-plugins-base-libs() {
    pkgdesc+=" - base"
    depends=(
        'glib2'
        'glibc'
        'graphene'
        "gstreamer>=${pkgver}"
        'iso-codes'
        'libdrm'
        'libglvnd'
        'libgudev'
        'libjpeg-turbo'
        'libpng'
        'libx11'
        'libxcb'
        'libxext'
        'libxi'
        'libxv'
        'mesa'
        'orc'
        'wayland'
        'zlib'
    )

    mv ${pkgname}/* ${pkgdir}
}
