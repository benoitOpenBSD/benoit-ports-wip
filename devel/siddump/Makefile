
COMMENT =		C64 music debug output utility

DISTNAME =		siddump-v1.11-20260810
CATEGORIES =		devel

MAINTAINER =		Benoit Lecocq <benoit@openbsd.org>

# BSD
PERMIT_PACKAGE =	Yes

SITES =			${SITES_GITHUB}

HOMEPAGE =		https://github.com/cadaver/siddump

GH_ACCOUNT =		cadaver
GH_PROJECT =		siddump
GH_COMMIT =		6df5e1d3080efb057b35c7cd874bacc8be7eb292

WANTLIB +=		c m

USE_GMAKE =		Yes
ALL_TARGET =		siddump

NO_TEST =		Yes

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/siddump ${PREFIX}/bin/

.include <bsd.port.mk>
