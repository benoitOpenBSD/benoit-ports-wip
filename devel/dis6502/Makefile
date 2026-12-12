
COMMENT =		disassembler for 6502 processors 

DISTNAME =		dis6502-0.13
CATEGORIES =		devel

MAINTAINER =		Benoit Lecocq <benoit@openbsd.org>

# GPLv2
PERMIT_PACKAGE =	Yes

SITES =			${SITES_GITHUB}

HOMEPAGE =		https://github.com/SteveFosdick/dis6502

GH_ACCOUNT =		SteveFosdick
GH_PROJECT =		dis6502
GH_COMMIT =		219b01176239b16e500a35b71fbbb4974d8f0a9f

WANTLIB +=		c

USE_GMAKE =		Yes

BUILD_DEPENDS =		textproc/py-docutils

NO_TEST =		Yes

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/dis6502 ${PREFIX}/bin/
	${INSTALL_MAN} ${WRKSRC}/dis6502.1 ${PREFIX}/man/man1

.include <bsd.port.mk>
