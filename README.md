# Гуртові склади — лабораторна робота №10

Варіант 14. Навчальний Java-проєкт каталогу гуртових складів на Spring Boot, Maven та JDBC/H2.

## Завантаження проєкту

- `LR10_KPZ_Sabadash_14_Project.zip` — повний вихідний код із файлами вебзастосунку.
- `warehouse-lab10.bundle` — Git-репозиторій з історією комітів та гілкою документації.

Для відновлення початкового Git-репозиторію завантажте bundle та виконайте:

```sh
git clone warehouse-lab10.bundle warehouse-lab10
cd warehouse-lab10
git log --oneline --graph --all
mvn clean package
mvn spring-boot:run
```

Потрібні JDK 17 або новіший та Maven. Вебкаталог доступний за адресою `http://127.0.0.1:8080/`.
