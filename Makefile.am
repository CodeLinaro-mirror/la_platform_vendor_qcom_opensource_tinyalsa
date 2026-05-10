pkgconfigdir = $(libdir)/pkgconfig
pkgconfig_DATA = tinyalsa.pc
EXTRA_DIST = $(pkgconfig_DATA)

AM_CFLAGS = -Wundef \
        -Wstrict-prototypes \
        -Wno-trigraphs \
        -g -O0 \
        -fno-inline \
        -fno-short-enums \
        -fpic \
        -fstack-protector-all

AM_CFLAGS += -I $(top_srcdir)/include

h_sources = ${top_srcdir}/include/tinyalsa/asoundlib.h \
            ${top_srcdir}/include/tinyalsa/mixer.h \
            ${top_srcdir}/include/tinyalsa/pcm.h \
            ${top_srcdir}/include/tinyalsa/version.h \
            ${top_srcdir}/include/tinyalsa/attributes.h \
            ${top_srcdir}/include/tinyalsa/plugin.h

c_sources = ${top_srcdir}/src/mixer.c \
            ${top_srcdir}/src/pcm.c \
            ${top_srcdir}/src/mixer_hw.c \
            ${top_srcdir}/src/mixer_plugin.c \
            ${top_srcdir}/src/pcm_hw.c \
            ${top_srcdir}/src/pcm_plugin.c \
            ${top_srcdir}/src/snd_card_plugin.c

library_includedir = $(includedir)/tinyalsa/
library_include_HEADERS = $(h_sources)

lib_LTLIBRARIES        = libtinyalsa.la
libtinyalsa_la_SOURCES = $(c_sources)
libtinyalsa_la_CFLAGS  = $(AM_CFLAGS)
libtinyalsa_la_CFLAGS  += -D__unused=__attribute__\(\(__unused__\)\)
libtinyalsa_la_CFLAGS  += -DNDEBUG
libtinyalsa_la_LDFLAGS = -shared -avoid-version

if USE_GLIB
libtinyalsa_la_CFLAGS += $(GLIB_CFLAGS) -include glib.h
libtinyalsa_la_LIBADD = $(GLIB_LIBS)
endif

if USE_G_STR_FUNC
libtinyalsa_la_CFLAGS += -Dstrlcpy=g_strlcpy -Dstrlcat=g_strlcat
endif

if PLUGIN_SUPPORTED
libtinyalsa_la_CFLAGS += -DTINYALSA_USES_PLUGINS
endif

bin_PROGRAMS = tinyplay tinycap tinymix

bin_cflags = $(AM_CFLAGS) -D__unused=__attribute__\(\(__unused__\)\)
bin_ldadd  = libtinyalsa.la -ldl

if USE_GLIB
bin_cflags += $(GLIB_CFLAGS) -include glib.h
bin_ldadd  += $(GLIB_LIBS)
endif

if USE_G_STR_FUNC
bin_cflags += -Dstrlcpy=g_strlcpy -Dstrlcat=g_strlcat
endif

tinyplay_SOURCES = ${top_srcdir}/utils/tinyplay.c
tinyplay_CFLAGS  = $(bin_cflags)
tinyplay_LDADD   = $(bin_ldadd)

tinycap_SOURCES = ${top_srcdir}/utils/tinycap.c
tinycap_CFLAGS  = $(bin_cflags)
tinycap_LDADD   = $(bin_ldadd)

tinymix_SOURCES = ${top_srcdir}/utils/tinymix.c
tinymix_CFLAGS  = $(bin_cflags)
tinymix_LDADD   = $(bin_ldadd)
