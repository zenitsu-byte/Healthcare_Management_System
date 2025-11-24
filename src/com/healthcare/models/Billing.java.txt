package com.healthcare.models;

import java.time.LocalDate;
import java.math.BigDecimal;

public class Billing {
    private int billId;
    private int patientId;
    private int appointmentId;
    private BigDecimal amount;
    private String description;
    private String paymentStatus;
    private LocalDate paymentDate;
    
    // Constructors
    public Billing() {}
    
    public Billing(int patientId, int appointmentId, BigDecimal amount,
                   String description, String paymentStatus) {
        this.patientId = patientId;
        this.appointmentId = appointmentId;
        this.amount = amount;
        this.description = description;
        this.paymentStatus = paymentStatus;
    }
    
    // Getters and Setters
    public int getBillId() { return billId; }
    public void setBillId(int billId) { this.billId = billId; }
    
    public int getPatientId() { return patientId; }
    public void setPatientId(int patientId) { this.patientId = patientId; }
    
    public int getAppointmentId() { return appointmentId; }
    public void setAppointmentId(int appointmentId) { this.appointmentId = appointmentId; }
    
    public BigDecimal getAmount() { return amount; }
    public void setAmount(BigDecimal amount) { this.amount = amount; }
    
    public String getDescription() { return description; }
    public void setDescription(String description) { this.description = description; }
    
    public String getPaymentStatus() { return paymentStatus; }
    public void setPaymentStatus(String paymentStatus) { this.paymentStatus = paymentStatus; }
    
    public LocalDate getPaymentDate() { return paymentDate; }
    public void setPaymentDate(LocalDate paymentDate) { this.paymentDate = paymentDate; }
    
    @Override
    public String toString() {
        return "Billing{" +
                "billId=" + billId +
                ", patientId=" + patientId +
                ", amount=" + amount
