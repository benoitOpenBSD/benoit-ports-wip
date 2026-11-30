COMMENT =		capture tool for WCH BLE Analyzer Pro

GH_ACCOUNT =		xecaz
GH_PROJECT =		BLE-Analyzer-pro-linux-capture
GH_COMMIT =		36805b1c2f164b22c01d305b5618118b3bc3601b
DISTNAME =		wch_capture-0.0.20260319

MAINTAINER =		Sebastian Reitenbach <sebastia@openbsd.org>

CATEGORIES =		comms

PERMIT_PACKAGE =	no copyright license grant

WANTLIB +=		c usb-1.0

LIB_DEPENDS =		devel/libusb1

USE_GMAKE =		Yes
NO_TEST =		Yes

MAKE_FLAGS +=		CFLAGS="${CFLAGS} -I${LOCALBASE}/include"

do-install:
	${INSTALL_PROGRAM} ${WRKSRC}/wch_capture ${PREFIX}/bin/

.include <bsd.port.mk>

