# --- STEP 1: Input Data Asli ---
data <- data.frame(
  daerah = c("Kab. Blitar", "Kab. Malang", "Kab. Pasuruan", "Kab. Sidoarjo", 
             "Kota Blitar", "Kota Malang", "Kota Pasuruan", "Kota Surabaya", "Kota Batu"),
  pendapatan = c(2515747373963, 4375225181903, 3658922547144, 5020195448695,
                 928568700000, 2344815945240, 941695238981, 9604779764106, 1048203255939),
  belanja = c(2618832034112, 4303906080715, 3733513100897, 5001778000000,
              958762098235, 2596706284340, 1010778968258, 9543590902775, 1110976423794)
)

# --- STEP 2: Tambahkan kolom rasio belanja/pendapatan ---
data$rasio <- data$belanja / data$pendapatan

# --- STEP 3: Standardisasi Pendapatan & Belanja (Z-score) ---
X_std <- scale(data[, c("pendapatan", "belanja")])
colnames(X_std) <- c("std_pendapatan", "std_belanja")

# --- STEP 4: Uji Multikolinearitas (VIF) ---
X <- as.matrix(cbind(1, X_std))  # tambah intercept
y <- as.matrix(data$rasio)

n <- nrow(data)
I <- diag(n)
J <- matrix(1, n, n)

H <- X %*% solve(t(X) %*% X) %*% t(X)
SSR <- t(y) %*% (H - (1/n)*J) %*% y
SST <- t(y) %*% (I - (1/n)*J) %*% y

R_squared <- SSR / SST
VIF <- 1 / (1 - R_squared)

# --- STEP 5: Metode Elbow untuk menentukan k optimal ---
set.seed(123)
sse <- sapply(1:6, function(k) {
  kmeans(X_std, centers = k, nstart = 25)$tot.withinss
})

library(ggplot2)
elbow_df <- data.frame(k = 1:6, SSE = sse)

ggplot(elbow_df, aes(x = k, y = SSE)) +
  geom_line(color = "black", size = 1.2) +
  geom_point(color = "red", size = 3) +
  labs(title = "Metode Elbow", x = "Jumlah Klaster (k)", y = "SSE") +
  theme_minimal()

# --- STEP 6: Clustering dengan K-Means (k = 3) ---
set.seed(123)
kmeans_result <- kmeans(X_std, centers = 3, nstart = 25)
data$cluster <- kmeans_result$cluster

# --- Hitung Jarak ke Tiap Centroid ---
centroid <- kmeans_result$centers

euclidean_distance <- function(row, center) {
  sqrt(sum((row - center)^2))
}

jarak_df <- as.data.frame(t(apply(X_std, 1, function(row) {
  sapply(1:nrow(centroid), function(i) euclidean_distance(row, centroid[i, ]))
})))

colnames(jarak_df) <- c("jarak_C1", "jarak_C2", "jarak_C3")

# --- Gabungkan Semua Data ---
data_final <- cbind(data, round(X_std, 4), round(jarak_df, 3))

# --- Visualisasi Klaster (Warna Mencolok: Merah, Hijau, Biru) ---
library(ggrepel)
plot_df <- cbind(data, X_std)

ggplot(plot_df, aes(x = std_pendapatan, y = std_belanja, 
                    color = as.factor(cluster), label = daerah)) +
  geom_point(size = 5) +
  geom_text_repel(size = 4, fontface = "bold", max.overlaps = Inf) +
  scale_color_manual(values = c("red", "green3", "blue")) +
  labs(
    title = "Hasil Klaster K-Means",
    x = "Pendapatan (standar)",
    y = "Belanja (standar)",
    color = "Klaster"
  ) +
  theme_minimal(base_size = 14)

data_final
