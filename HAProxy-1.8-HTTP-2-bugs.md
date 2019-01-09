Update: All bugs are fixed.

HAProxy 1.8 has several HTTP/2 bugs.

* [tune.h2.initial-window-size not applied to connection windows](https://www.mail-archive.com/haproxy@formilux.org/msg28768.html) (Fixed by "mux-h2: advertise a larger connection window size")
* [h2 connection flow-control window leaks](https://www.mail-archive.com/haproxy@formilux.org/msg28780.html) (Irrelevant after the above fix)
* [h2 DATA padding ignored in flow control](https://www.mail-archive.com/haproxy@formilux.org/msg28781.html) (Fixed by "h2: properly account for DATA padding in flow control")
* [h2 sending RSTs in response to RSTs](https://www.mail-archive.com/haproxy@formilux.org/msg28791.html) (Fixed by "h2: ensure we can never send an RST_STREAM in response to an RST_STREAM")

The first two bugs make long h2 connections unusable. h2 CONNECT tunnels use multiple h2 streams inside an h2 connection, requiring the h2 connection to be persistent.

This patch is needed on top of 1.8.3.
```diff
--- a/src/mux_h2.c	2017-12-31 01:13:19.000000000 +0800
+++ b/src/mux_h2.c	2018-01-26 12:51:05.474767335 +0800
@@ -399,7 +399,7 @@ static int h2c_frt_init(struct connectio
 	h2c->max_id = -1;
 	h2c->errcode = H2_ERR_NO_ERROR;
 	h2c->flags = H2_CF_NONE;
-	h2c->rcvd_c = 0;
+	h2c->rcvd_c = 0x7fffffff - 65535;
 	h2c->rcvd_s = 0;
 	h2c->nb_streams = 0;
 
@@ -1806,6 +1806,9 @@ static void h2_process_demux(struct h2c
 			h2c->dpl = 0;
 			h2c->st0 = H2_CS_FRAME_P;
 			h2_skip_frame_hdr(h2c->dbuf);
+			if (h2c->dft == H2_FT_DATA) {
+				h2c->rcvd_c += h2c->dfl;
+			}
 		}
 
 		/* Only H2_CS_FRAME_P and H2_CS_FRAME_A here */
@@ -1861,7 +1864,8 @@ static void h2_process_demux(struct h2c
 				goto strm_err;
 			}
 
-			if (h2s->flags & H2_SF_RST_RCVD) {
+			if (h2s->flags & H2_SF_RST_RCVD &&
+			    h2c->dft != H2_FT_RST_STREAM) {
 				/* RFC7540#5.1:closed: an endpoint that
 				 * receives any frame other than PRIORITY after
 				 * receiving a RST_STREAM MUST treat that as a
@@ -2764,7 +2768,7 @@ static int h2_frt_transfer_data(struct h
 		/* skip the padlen byte */
 		bi_del(h2c->dbuf, 1);
 		h2c->dfl--;
-		h2c->rcvd_c++; h2c->rcvd_s++;
+		h2c->rcvd_s++;
 		h2c->dff &= ~H2_F_DATA_PADDED;
 	}
 
@@ -2807,7 +2811,6 @@ static int h2_frt_transfer_data(struct h
 	 */
 	bi_del(h2c->dbuf, flen);
 	h2c->dfl    -= flen;
-	h2c->rcvd_c += flen;
 	h2c->rcvd_s += flen;  // warning, this can also affect the closed streams!
 
 	if (h2c->dfl > h2c->dpl) {
@@ -2817,6 +2820,9 @@ static int h2_frt_transfer_data(struct h
 		return flen;
 	}
 
+	h2c->rcvd_s += h2c->dpl;
+	h2c->dpl = 0;
+
 	/* here we're done with the frame, all the payload (except padding) was
 	 * transferred.
 	 */
```