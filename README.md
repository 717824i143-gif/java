import java.util.*;

// TariffPlan (Base Class)
abstract class TariffPlan {
    protected double unitRate;

    public TariffPlan(double unitRate) {
        this.unitRate = unitRate;
    }

    public abstract double calculateBill(int units);
}

// DomesticTariff (Subclass of TariffPlan)
class DomesticTariff extends TariffPlan {
    private static final double FIXED_CHARGES = 20.0;

    public DomesticTariff(double unitRate) {
        super(unitRate);
    }

    @Override
    public double calculateBill(int units) {
        double amount = units * unitRate;
        if (units > 100) {
            amount += FIXED_CHARGES; // surcharge for consumption above 100 units
        }
        return amount;
    }
}

// CommercialTariff (Subclass of TariffPlan)
class CommercialTariff extends TariffPlan {
    private static final double SURCHARGE = 0.15; // 15% surcharge for commercial tariffs

    public CommercialTariff(double unitRate) {
        super(unitRate);
    }

    @Override
    public double calculateBill(int units) {
        double amount = units * unitRate;
        return amount + (amount * SURCHARGE); // Applying surcharge
    }
}

// Consumer Class
class Consumer {
    private String consumerId;
    private String name;
    private String address;
    private TariffPlan tariffPlan;
    private String status;

    public Consumer(String consumerId, String name, String address, TariffPlan tariffPlan, String status) {
        this.consumerId = consumerId;
        this.name = name;
        this.address = address;
        this.tariffPlan = tariffPlan;
        this.status = status;
    }

    public String getConsumerId() { return consumerId; }
    public String getName() { return name; }
    public String getAddress() { return address; }
    public TariffPlan getTariffPlan() { return tariffPlan; }
    public String getStatus() { return status; }

    public void setStatus(String status) { this.status = status; }
    public void setTariffPlan(TariffPlan tariffPlan) { this.tariffPlan = tariffPlan; }
}

// Meter Class
class Meter {
    private String meterId;
    private Consumer consumer;
    private int lastReading;
    private Date lastReadingDate;
    private String health;

    public Meter(String meterId, Consumer consumer, int lastReading, Date lastReadingDate, String health) {
        this.meterId = meterId;
        this.consumer = consumer;
        this.lastReading = lastReading;
        this.lastReadingDate = lastReadingDate;
        this.health = health;
    }

    public int getLastReading() { return lastReading; }
    public Date getLastReadingDate() { return lastReadingDate; }
    public void setLastReading(int lastReading) { this.lastReading = lastReading; }
    public void setLastReadingDate(Date lastReadingDate) { this.lastReadingDate = lastReadingDate; }
    public String getHealth() { return health; }
}

// Bill Class
class Bill {
    private String billNo;
    private Consumer consumer;
    private int units;
    private double amount;
    private Date dueDate;
    private String state; // e.g., "Paid", "Unpaid"

    public Bill(String billNo, Consumer consumer, int units, double amount, Date dueDate, String state) {
        this.billNo = billNo;
        this.consumer = consumer;
        this.units = units;
        this.amount = amount;
        this.dueDate = dueDate;
        this.state = state;
    }

    public String getBillNo() { return billNo; }
    public String getState() { return state; }
    public void setState(String state) { this.state = state; }
    public double getAmount() { return amount; }
    public void setAmount(double amount) { this.amount = amount; }
}

// UtilityService Class
class UtilityService {
    private Map<String, Consumer> consumers = new HashMap<>();
    private Map<String, Meter> meters = new HashMap<>();
    private List<Bill> bills = new ArrayList<>();

    // Register a consumer
    public void registerConsumer(Consumer consumer) {
        consumers.put(consumer.getConsumerId(), consumer);
    }

    // Record meter reading
    public void recordReading(String meterId, int newReading, Date readingDate) {
        Meter meter = meters.get(meterId);
        if (meter != null) {
            meter.setLastReading(newReading);
            meter.setLastReadingDate(readingDate);
        }
    }

    // Generate bill (Method Overloading)
    public Bill generateBill(Consumer consumer, int units) {
        return generateBill(consumer, units, false); // Overloading example
    }

    public Bill generateBill(Consumer consumer, int units, boolean peakHours) {
        double amount = consumer.getTariffPlan().calculateBill(units);
        if (peakHours) {
            amount += 50; // Adding surcharge for peak hours
        }
        Bill bill = new Bill(UUID.randomUUID().toString(), consumer, units, amount, new Date(), "Unpaid");
        bills.add(bill);
        return bill;
    }

    // Apply surcharge method (polymorphic example for specific tariffs)
    public void applySurcharge(Bill bill) {
        if (bill.getConsumer().getTariffPlan() instanceof CommercialTariff) {
            bill.setAmount(bill.getAmount() * 1.10); // 10% surcharge for commercial tariffs
        }
    }

    // Record payment
    public void recordPayment(String billNo) {
        for (Bill bill : bills) {
            if (bill.getBillNo().equals(billNo)) {
                bill.setState("Paid");
            }
        }
    }

    // Generate aging report
    public void generateAgingReport() {
        for (Bill bill : bills) {
            long daysOverdue = (new Date().getTime() - bill.getDueDate().getTime()) / (1000 * 60 * 60 * 24);
            System.out.println("Bill No: " + bill.getBillNo() + ", Consumer: " + bill.getConsumer().getName() +
                               ", Days Overdue: " + daysOverdue);
        }
    }

    // Generate revenue by tariff type
    public void generateRevenueReport() {
        double totalRevenue = 0;
        for (Bill bill : bills) {
            totalRevenue += bill.getAmount();
        }
        System.out.println("Total Revenue: " + totalRevenue);
    }
}

// Main Class
public class UtilityAppMain {
    public static void main(String[] args) {
        // Create tariff plans
        TariffPlan domesticTariff = new DomesticTariff(2.5);
        TariffPlan commercialTariff = new CommercialTariff(5.0);

        // Create consumers
        Consumer consumer1 = new Consumer("C001", "John Doe", "123 Elm Street", domesticTariff, "Active");
        Consumer consumer2 = new Consumer("C002", "Jane Smith", "456 Oak Street", commercialTariff, "Active");

        // Register consumers
        UtilityService utilityService = new UtilityService();
        utilityService.registerConsumer(consumer1);
        utilityService.registerConsumer(consumer2);

        // Create meters
        Meter meter1 = new Meter("M001", consumer1, 120, new Date(), "Healthy");
        Meter meter2 = new Meter("M002", consumer2, 200, new Date(), "Healthy");

        // Record readings
        utilityService.recordReading("M001", 150, new Date());
        utilityService.recordReading("M002", 250, new Date());

        // Generate bills
        Bill bill1 = utilityService.generateBill(consumer1, 150);
        Bill bill2 = utilityService.generateBill(consumer2, 250, true); // Peak hours

        // Apply surcharge (if applicable)
        utilityService.applySurcharge(bill2);

        // Record payments
        utilityService.recordPayment(bill1.getBillNo());

        // Print reports
        utilityService.generateAgingReport();
        utilityService.generateRevenueReport();
    }
}
