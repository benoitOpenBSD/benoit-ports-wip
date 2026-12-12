
COMMENT =		portable Motorola M680x0 processor emulation engine

DISTNAME =		musashi-4.10pl20260308
CATEGORIES =		emulators

MAINTAINER =		Benoit Lecocq <benoit@openbsd.org>

# BSD
PERMIT_PACKAGE =	Yes

SITES =			${SITES_GITHUB}

HOMEPAGE =		https://github.com/kstenerud/Musashi

GH_ACCOUNT =		kstenerud
GH_PROJECT =		Musashi
GH_COMMIT =		313ebf1bd9f4d0d93341eb5ce21fd8a119e9dbdd

WANTLIB +=		c

NO_TEST =		Yes

USE_GMAKE =		Yes

do-install:
			${INSTALL_DATA_DIR} ${PREFIX}/share/musashi/example
			cp ${WRKSRC}/*.{o,txt,c,h} ${PREFIX}/share/musashi
			cp -R ${WRKSRC}/example/* ${PREFIX}/share/musashi/example/

.include <bsd.port.mk>
