
COMMENT =		a ZX Second-Emulator And Released for UniX

DISTNAME =		zesarux
PKGNAME =		zesarux-v13.1-beta1-261212
CATEGORIES =		emulators

MAINTAINER =		Benoit Lecocq <benoit@openbsd.org>

# GPLv3
PERMIT_PACKAGE =	Yes

SITES =			${SITES_GITHUB}

HOMEPAGE =		https://github.com/chernandezba/zesarux

GH_ACCOUNT =		chernandezba
GH_PROJECT =		zesarux
GH_COMMIT =		ed80b7e1cf95f5196ce061c93c766887e4682558

WANTLIB +=		c m curses

#USE_GMAKE =		Yes

#NO_TEST =		Yes
	
do-build:
	cd ${WRKBUILD}/src && ./configure

.include <bsd.port.mk>
