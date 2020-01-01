Welcome to the problems wiki!
1.
scene：multi thread execute SQL -- insert * on duplicate key;
problem：dead lock occur
reason：when using insert * on duplicate key，process check out the existence of this key before deciding whether to update. however the process need set record read lock while another process which has get read lock and has not write lock at the same time. now, two process which has read lock wait another process release read lock for get write lock. dead lock occur;