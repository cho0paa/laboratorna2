# laboratorna2

import java.util.regex.Matcher;
import java.util.regex.Pattern;

public class UkrainianPhoneValidator {
    public static void main(String[] args) {

        // Регулярний вираз
        String patterns =
                "^(?:\\+?38)?\\s*\\(?(0\\d{2}|\\d{2})\\)?[\\s-]*\\d{3}[\\s-]*\\d{2}[\\s-]*\\d{2,3}$";

        String[] validPhoneNumbers = {
                "380505923501",
                "+380505923501",
                "+38 050 592 35 01",
                "+38 (050) 592 35 01",
                "+38 (050) 592-35-01",
                "+38 (050) 592-3-501",
                "(050) 592-35-01",
                "050 592 35 01",
                "050-592-3-501",
                "+80 (50) 592 35 01",
                "380 (50) 592 35 01",
                "+380 50 592-35-01"
        };

        Pattern pattern = Pattern.compile(patterns);

        for (String phoneNumber : validPhoneNumbers) {
            Matcher matcher = pattern.matcher(phoneNumber);
            if (matcher.matches()) {
                System.out.println(phoneNumber + " ✅ Валідний");
            } else {
                System.out.println(phoneNumber + " ❌ НЕвалідний");
            }
        }
    }
}
