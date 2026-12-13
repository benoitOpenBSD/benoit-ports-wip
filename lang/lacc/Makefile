
COMMENT =	simple, self-hosting C compiler
DISTNAME =	lacc-0.0.1pl20220521
CATEGORIES =	lang

GH_ACCOUNT =	larmel
GH_PROJECT =	lacc
GH_COMMIT =	30839843daaff9d87574b5854854c9ee4610cdcd

MAINTAINER =	Benoit Lecocq <benoit@openbsd.org>

# MIT
PERMIT_PACKAGE =	Yes

WANTLIB += c

BUILD_DEPENDS =	sysutils/coreutils

USE_GMAKE =	Yes

do-build:
		cd ${WRKBUILD} && ./configure && ${GMAKE}
        
.include <bsd.port.mk>
