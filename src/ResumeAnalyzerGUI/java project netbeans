package ResumeAnalyzerGUI;

import javax.swing.*;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.io.File;
import java.util.*;
import java.util.regex.*;

import org.apache.pdfbox.pdmodel.PDDocument;
import org.apache.pdfbox.text.PDFTextStripper;

import org.jfree.chart.ChartFactory;
import org.jfree.chart.ChartPanel;
import org.jfree.chart.JFreeChart;
import org.jfree.chart.plot.PlotOrientation;
import org.jfree.data.general.DefaultPieDataset;
import org.jfree.data.category.DefaultCategoryDataset;

public class ResumeAnalyzerGUI extends JFrame {

    private static final Map<String, Integer> sections = new LinkedHashMap<>();

    static {
        sections.put("Education", 15);
        sections.put("Skills", 20);
        sections.put("Experience", 20);
        sections.put("Projects", 15);
        sections.put("Python", 10);
        sections.put("Java", 10);
        sections.put("SQL", 5);
        sections.put("Machine Learning", 5);
    }

    public ResumeAnalyzerGUI() {

        setTitle("AI Resume Analyzer");
        setSize(900, 600);
        setLocationRelativeTo(null);
        setDefaultCloseOperation(EXIT_ON_CLOSE);

        JButton uploadBtn = new JButton("Upload Resume (PDF)");
        uploadBtn.setFont(new Font("Segoe UI", Font.BOLD, 16));
        uploadBtn.setBackground(new Color(200, 0, 0));
        uploadBtn.setForeground(Color.WHITE);

        uploadBtn.addActionListener(e -> analyzeResume());

        setLayout(new BorderLayout());
        add(uploadBtn, BorderLayout.NORTH);
    }

    private void analyzeResume() {

        JFileChooser chooser = new JFileChooser();
        int option = chooser.showOpenDialog(this);

        if (option != JFileChooser.APPROVE_OPTION)
            return;

        File file = chooser.getSelectedFile();

        if (!file.getName().toLowerCase().endsWith(".pdf")) {
            JOptionPane.showMessageDialog(this, "Please upload a PDF file!");
            return;
        }

        try (PDDocument document = PDDocument.load(file)) {

            PDFTextStripper stripper = new PDFTextStripper();
            String text = stripper.getText(document).toLowerCase();

            int score = 0;

            DefaultTableModel model = new DefaultTableModel();
            model.addColumn("Section");
            model.addColumn("Score");

            DefaultPieDataset pieDataset = new DefaultPieDataset();
            DefaultCategoryDataset barDataset = new DefaultCategoryDataset();

            for (String key : sections.keySet()) {

                Pattern pattern = Pattern.compile("\\b" + Pattern.quote(key.toLowerCase()) + "\\b");
                Matcher matcher = pattern.matcher(text);

                int value = 0;

                if (matcher.find()) {
                    value = sections.get(key);
                    score += value;
                }

                model.addRow(new Object[]{key, value});
                barDataset.addValue(value, "Score", key);
            }

            score = Math.min(score, 100);

            pieDataset.setValue("Score", score);
            pieDataset.setValue("Remaining", 100 - score);

            // Create Charts
            JFreeChart pieChart = ChartFactory.createPieChart(
                    "Overall Score", pieDataset, true, true, false);

            JFreeChart barChart = ChartFactory.createBarChart(
                    "Section-wise Scores",
                    "Sections",
                    "Score",
                    barDataset,
                    PlotOrientation.VERTICAL,
                    false, true, false);

            ChartPanel piePanel = new ChartPanel(pieChart);
            ChartPanel barPanel = new ChartPanel(barChart);

            // Styled Table
            JTable table = new JTable(model);
            table.setRowHeight(28);
            table.getTableHeader().setBackground(new Color(200, 0, 0));
            table.getTableHeader().setForeground(Color.WHITE);

            JScrollPane tableScroll = new JScrollPane(table);

            // Score Card
            JLabel scoreCard = new JLabel("TOTAL SCORE: " + score + "%", JLabel.CENTER);
            scoreCard.setFont(new Font("Segoe UI", Font.BOLD, 32));
            scoreCard.setOpaque(true);
            scoreCard.setForeground(Color.WHITE);

            if (score >= 80)
                scoreCard.setBackground(new Color(0, 150, 0));
            else if (score >= 60)
                scoreCard.setBackground(new Color(255, 140, 0));
            else
                scoreCard.setBackground(new Color(200, 0, 0));

            // Layout
            JPanel chartsPanel = new JPanel(new GridLayout(1, 2, 20, 20));
            chartsPanel.setBorder(BorderFactory.createEmptyBorder(15, 15, 15, 15));
            chartsPanel.add(piePanel);
            chartsPanel.add(barPanel);

            JPanel mainPanel = new JPanel(new BorderLayout(10, 10));
            mainPanel.setBackground(Color.WHITE);
            mainPanel.add(scoreCard, BorderLayout.NORTH);
            mainPanel.add(chartsPanel, BorderLayout.CENTER);
            mainPanel.add(tableScroll, BorderLayout.SOUTH);

            JDialog dashboard = new JDialog(this, "Resume Analytics Dashboard", true);
            dashboard.setContentPane(mainPanel);
            dashboard.setSize(1100, 750);
            dashboard.setLocationRelativeTo(this);
            dashboard.setVisible(true);

        } catch (Exception ex) {
            JOptionPane.showMessageDialog(this, "Error reading PDF: " + ex.getMessage());
        }
    }

    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            new ResumeAnalyzerGUI().setVisible(true);
        });
    }
}